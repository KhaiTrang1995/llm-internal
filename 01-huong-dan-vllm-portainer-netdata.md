---
type: guide
feature: llm-internal
slug: vllm-portainer-netdata
status: review
lang: vi
owner: TECHSpherex
created: 2026-08-13
updated: 2026-08-16
changelog:
  - 2026-08-16: Thêm mục 11.4 và 11.5 về ghi vết request qua LiteLLM, thêm service PostgreSQL, ghi rõ evaluation nằm ngoài phạm vi. Checklist lên 19 mục.
  - 2026-08-14: Bản đầu tiên công bố cho cộng đồng — 18 mục, 3 stack Compose, checklist nghiệm thu 17 mục.
---

# Ảo hoá LLM bằng vLLM, quản lý bằng Portainer CE và giám sát bằng Netdata

> Hướng dẫn triển khai một cụm inference LLM tự vận hành theo chuẩn MLOps: **vLLM** làm lớp phục vụ model, **LiteLLM** làm gateway, **Portainer CE** làm control plane cho container, **Netdata** làm lớp quan sát.

> 🇬🇧 **English readers** — this deployment guide is Vietnamese only. The architecture overview, component table and acceptance checklist are available in English in the [README](README.md#-english), and the architecture diagram has an English edition at [`diagrams/architecture-llm-internal-en.png`](diagrams/architecture-llm-internal-en.png). Every Compose file, command and metric name below is language-neutral and can be read as-is.

---

## 1. Tóm tắt và phạm vi

### 1.1 Đối tượng đọc

Bài này viết cho người đã quen Docker Compose và đang cần đưa một model ngôn ngữ vào chạy nội bộ ở mức **vận hành được**, không phải mức "chạy thử trên máy cá nhân". Bạn không cần biết trước vLLM, nhưng cần đọc được file YAML và dùng được terminal Linux.

### 1.2 Trong phạm vi

- Dựng cụm inference một đến vài node GPU bằng Docker Compose.
- Quản lý vòng đời stack bằng Portainer CE theo mô hình GitOps.
- Thu thập đồng thời metric hạ tầng, metric GPU và metric ứng dụng của vLLM trong cùng một agent Netdata.
- Đặt cảnh báo dựa trên chỉ số thật của lớp serving, không chỉ dựa trên CPU và RAM.

### 1.3 Ngoài phạm vi

Những phần dưới đây cố tình để trống vì mỗi tổ chức có ràng buộc rất khác nhau, đưa vào sẽ thành lời khuyên sai:

| Chủ đề | Vì sao không đưa vào |
|---|---|
| Fine-tune, LoRA, huấn luyện | Là bài toán khác hẳn về hạ tầng và vòng đời dữ liệu |
| Kubernetes, autoscaling theo tải | Bài này giải bài toán một đến vài node; lên K8s là quyết định khác, xem mục 18 |
| RAG, vector database, agent framework | Nằm phía trên gateway, không ảnh hưởng cách vận hành lớp serving |
| SSO, OIDC, phân quyền theo phòng ban | Phụ thuộc hệ thống danh tính sẵn có của từng nơi |
| Chọn model nào tốt nhất | Phụ thuộc dữ liệu và tiêu chí đánh giá riêng |
| Đánh giá chất lượng model (evaluation) | Cần bộ dữ liệu vàng, tiêu chí chấm và quy trình chạy lại mỗi lần đổi model — tự nó dài hơn cả bài này. Mục 11.4 lo phần ghi vết, còn chấm điểm câu trả lời thì không |

### 1.4 Giả định

1. Bạn có toàn quyền `sudo` trên host và host chưa cài sẵn Docker phiên bản cũ.
2. GPU là NVIDIA, không phải AMD hay Intel. Đường đi với ROCm khác đáng kể.
3. Host có kết nối Internet ở lần triển khai đầu để tải image và weight model. Mục 8.5 mô tả cách chạy sau đó trong môi trường không có Internet.
4. Toàn bộ giá trị nhạy cảm trong bài là **placeholder**. Không có IP, token hay khoá thật nào.

### 1.5 Môi trường tham chiếu

Đây là môi trường tôi kiểm chứng các bước trong bài. Phiên bản khác vẫn chạy được, nhưng nếu gặp lỗi lạ thì hãy so lại bảng này trước.

| Thành phần | Phiên bản tham chiếu | Ngưỡng tối thiểu |
|---|---|---|
| Hệ điều hành | Ubuntu 24.04 LTS | Ubuntu 22.04 LTS |
| Driver NVIDIA | 550.x | 550 (yêu cầu của CUDA 12.4) |
| Docker Engine | 27.x | 24.0 (cần Compose plugin v2) |
| Docker Compose plugin | v2.29 | v2.20 |
| NVIDIA Container Toolkit | 1.16 | 1.14 |
| GPU | 1–2 card Ampere trở lên, 24 GB VRAM mỗi card | 16 GB VRAM cho model 7B lượng tử hoá |
| RAM host | 64 GB | 32 GB |
| Ổ đĩa | 500 GB NVMe | 200 GB (weight model chiếm phần lớn) |

---

## 2. Thuật ngữ

Bài dùng lại các thuật ngữ này nhiều lần, thống nhất cách hiểu ngay từ đầu:

| Thuật ngữ | Nghĩa trong bài |
|---|---|
| **PagedAttention** | Kỹ thuật của vLLM chia KV cache thành các block cố định giống phân trang bộ nhớ, nhờ đó không phải cấp phát liên tục một vùng VRAM lớn cho mỗi request |
| **Continuous batching** | Ghép request mới vào batch đang chạy ngay khi có chỗ trống, thay vì chờ cả batch cũ kết thúc |
| **KV cache** | Vùng VRAM lưu key và value của các token đã sinh. Đây là thứ ăn VRAM tăng dần theo độ dài hội thoại, không phải weight model |
| **Preempt** | Khi KV cache đầy, vLLM tạm đẩy một request ra khỏi batch để nhường chỗ. Request đó phải tính lại từ đầu, độ trễ tăng vọt |
| **TTFT** | Time To First Token — thời gian từ lúc gửi request đến lúc nhận token đầu tiên. Chỉ số người dùng cảm nhận rõ nhất |
| **TPOT** | Time Per Output Token — thời gian sinh mỗi token tiếp theo, quyết định cảm giác "chữ chạy nhanh hay chậm" |
| **Tensor parallel** | Chia một model lên nhiều GPU để chạy song song. Chỉ dùng khi model không vừa một GPU |
| **GitOps** | Trạng thái mong muốn của hệ thống nằm trong Git; công cụ triển khai tự đồng bộ theo Git thay vì người vào sửa tay trên server |
| **Control plane** | Lớp điều khiển vòng đời container: deploy, restart, xem log, phân quyền. Ở đây là Portainer |

---

## 3. Vì sao là bộ ba này

| Thành phần | Vai trò | Vì sao chọn |
|---|---|---|
| vLLM | Serving engine | PagedAttention và continuous batching cho throughput cao hơn nhiều lần so với chạy `transformers` thuần; expose sẵn API tương thích OpenAI nên mọi client có sẵn đều dùng được |
| LiteLLM | Model gateway | Một endpoint duy nhất cho nhiều model, quản lý API key, quota, fallback, logging |
| Portainer CE | Control plane | Deploy stack từ Git, xem log, exec, health, giới hạn tài nguyên, phân quyền, mà không cần SSH vào server |
| Netdata | Observability | Agent chạy trên từng node, độ phân giải 1 giây, tự phát hiện container Docker và GPU NVIDIA, có sẵn engine lưu trữ và alarm nên không cần dựng thêm Prometheus và Grafana |

Điểm quan trọng của Netdata trong bối cảnh này: nó có collector `go.d/prometheus`, mà vLLM lại expose metric ở định dạng Prometheus tại `/metrics`. Nghĩa là một agent duy nhất lấy được cả metric hạ tầng (CPU, RAM, disk, cgroup từng container, GPU qua `nvidia-smi`) lẫn metric ứng dụng (TTFT, KV cache, số request đang chờ).

Đây cũng là lý do bài này không dựng Prometheus và Grafana. Xem mục 12.7 để biết khi nào nên đổi ý, và mục 12.6 để hiểu vì sao Prometheus không phải nơi đọc log hay trace.

---

## 4. Kiến trúc tổng thể

```mermaid
flowchart TB
    subgraph clients["Lớp ứng dụng"]
        A1["Open WebUI / chat app"]
        A2["RAG · agent service"]
    end

    subgraph edge["Mạng ai-edge"]
        RP["Reverse proxy · TLS"]
        G["LiteLLM proxy<br/>định tuyến · API key · quota"]
    end

    subgraph backend["Mạng ai-backend — không publish ra ngoài"]
        V1["vLLM container A<br/>GPU 0 · loopback 8001"]
        V2["vLLM container B<br/>GPU 1 · loopback 8002"]
        DB[("PostgreSQL<br/>virtual key · ghi vết")]
    end

    subgraph infra["Lớp hạ tầng"]
        M["Kho model<br/>volume hf-cache"]
        GPU["NVIDIA Container Toolkit"]
    end

    subgraph ops["Lớp vận hành — network_mode host"]
        P["Portainer CE<br/>stack · log · health"]
        N["Netdata agent<br/>cgroup · GPU · host"]
        C["collector go.d/prometheus"]
    end

    A1 --> RP
    A2 --> RP
    RP --> G
    G --> V1
    G --> V2
    G --> DB
    V1 --> M
    V2 --> M
    V1 --> GPU
    V2 --> GPU

    P -.deploy / redeploy.-> backend
    N -.giám sát cgroup.-> backend
    C -.scrape /metrics qua loopback.-> V1
    C -.scrape /metrics qua loopback.-> V2
    C --> N
```

Các lớp tách bạch giúp bạn thay thế từng phần mà không đụng phần còn lại: đổi model chỉ chạm lớp serving, đổi chính sách quota chỉ chạm gateway, đổi cách cảnh báo chỉ chạm lớp vận hành.

Hai chi tiết trong sơ đồ đáng chú ý ngay từ đầu, vì chúng quyết định cách viết Compose ở các mục sau:

1. **Mạng tách làm hai.** `ai-edge` là nơi có thứ được publish ra ngoài; `ai-backend` chỉ chứa container vLLM và gateway, không có đường vào trực tiếp từ mạng ngoài.
2. **Netdata cố tình nằm ngoài cả hai mạng đó.** Nó chạy `network_mode: host` vì cần đọc namespace của host để lấy `/proc`, `/sys` và cgroup. Hệ quả là nó scrape metric vLLM qua loopback của host, chứ không qua tên service Docker. Mục 8.1 và 12.4 phụ thuộc trực tiếp vào điều này.

> **Sơ đồ đầy đủ** — bản chi tiết hơn, có thêm vùng biên DMZ, lớp hạ tầng và toàn bộ luồng vận hành: [`diagrams/architecture-llm-noi-bo.png`](diagrams/architecture-llm-noi-bo.png) · file nguồn draw.io: [`diagrams/architecture-llm-noi-bo.drawio`](diagrams/architecture-llm-noi-bo.drawio) · phần giải thích cách đọc: [README](README.md#kiến-trúc).

---

## 5. Chuẩn bị hạ tầng

### 5.1 Kiểm tra driver

```bash
nvidia-smi
```

Bảng GPU phải hiện ra kèm phiên bản driver từ 550 trở lên. Nếu chưa có driver, cài trước rồi khởi động lại máy.

### 5.2 Cài Docker Engine và Compose plugin

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker "$USER" && newgrp docker
docker compose version
```

Lệnh cuối phải trả về `v2.x`. Nếu ra `docker-compose version 1.x` thì bạn đang dùng bản binary cũ, các khối YAML trong bài sẽ không chạy đúng.

### 5.3 Cài NVIDIA Container Toolkit

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Kiểm tra GPU đã xuyên được vào container:

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

Nếu lệnh này chưa ra bảng GPU thì đừng đi tiếp. Mọi lỗi phía sau đều sẽ quy về đây.

### 5.4 Chọn một cách cấp GPU, đừng trộn

Có hai cách khai báo GPU trong Compose. Chúng làm cùng một việc, và trộn cả hai là nguồn gốc của rất nhiều cấu hình khó hiểu:

| Cách | Cú pháp | Khi nào dùng |
|---|---|---|
| Compose-native | `deploy.resources.reservations.devices` với `device_ids` | Mặc định trong bài này. Chỉ định được đúng GPU nào cho container nào |
| Runtime NVIDIA | `runtime: nvidia` cộng `NVIDIA_VISIBLE_DEVICES` | Khi container cần thấy toàn bộ GPU ở mức driver, ví dụ Netdata đọc `nvidia-smi` |

Trong bài, container vLLM dùng cách thứ nhất, container Netdata dùng cách thứ hai. Không container nào dùng cả hai.

### 5.5 Tạo mạng và volume dùng chung

```bash
docker network create ai-edge
docker network create ai-backend
docker volume create hf-cache
```

Tách hai mạng là yêu cầu về phân vùng mạng: `ai-edge` dành cho thứ có đường ra ngoài, `ai-backend` dành cho lớp serving. Container gọi nhau bằng tên service thay vì IP.

> **Biến thể siết chặt.** Có thể khai báo `ai-backend` là `internal: true` để lớp serving hoàn toàn không có đường ra Internet. Khi đó vLLM không tự tải weight từ Hugging Face được nữa, bạn phải nạp sẵn `hf-cache` theo mục 8.5 và đặt `HF_HUB_OFFLINE=1`. Đây là cấu hình đúng cho môi trường production khép kín, nhưng đừng bật ngay ở lần triển khai đầu.

---

## 6. Quản lý secret và biến môi trường

Làm mục này trước khi viết bất kỳ file Compose nào. Nếu để sau, gần như chắc chắn sẽ có một token bị commit nhầm.

### 6.1 Hai file, một commit một không

`.env.example` là file **có commit**, dùng làm hợp đồng: ai clone repo về cũng biết cần những biến gì.

```bash
# .env.example — commit file này, luôn để giá trị rỗng
HF_TOKEN=
VLLM_API_KEY=
LITELLM_MASTER_KEY=
LITELLM_DB_PASSWORD=
NETDATA_HOSTNAME=gpu-node-01
```

`.env` là file **không bao giờ commit**, chứa giá trị thật, nằm cạnh file Compose trên server.

```bash
cp .env.example .env
chmod 600 .env
```

Sinh khoá ngẫu nhiên thay vì tự nghĩ ra chuỗi:

```bash
echo "VLLM_API_KEY=sk-vllm-$(openssl rand -hex 24)"       >> .env
echo "LITELLM_MASTER_KEY=sk-master-$(openssl rand -hex 24)" >> .env
echo "LITELLM_DB_PASSWORD=$(openssl rand -hex 20)"             >> .env
```

`HF_TOKEN` lấy từ trang Access Tokens của tài khoản Hugging Face, chỉ cần quyền `read`.

### 6.2 Chặn ở tầng Git

File `.gitignore` của repo phải có tối thiểu:

```gitignore
.env
.env.*
!.env.example
*.key
*.pem
secrets/
```

Nếu lỡ commit token rồi thì xoá khỏi lịch sử là chưa đủ — phải **thu hồi token đó** ở phía Hugging Face rồi tạo cái mới. Token đã đẩy lên remote coi như đã lộ.

### 6.3 Khi deploy bằng Portainer thì `.env` nằm ở đâu

Đây là chỗ hay nhầm. Khi Portainer kéo stack từ Git repo, nó **không đọc** file `.env` trên server, vì thư mục làm việc là bản clone tạm của repo. Giá trị biến phải khai ở mục **Environment variables** trong màn hình tạo stack của Portainer, hoặc dùng tính năng đọc `.env` từ chính repo — mà repo thì không được chứa giá trị thật.

Kết luận thực dụng: khai secret trong UI Portainer, giữ repo hoàn toàn sạch. Với hạ tầng lớn hơn thì chuyển sang Docker secret hoặc một secret manager riêng.

---

## 7. Cài Portainer CE

```yaml
# portainer-stack.yml
services:
  portainer:
    image: portainer/portainer-ce:2.21.4        # ví dụ — thay bằng tag LTS bạn đã kiểm thử
    container_name: portainer
    restart: unless-stopped
    ports:
      - "127.0.0.1:9443:9443"                   # chỉ loopback, xem 7.2
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    mem_limit: 512m
    cpus: 0.50
    pids_limit: 200
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--no-check-certificate",
             "--spider", "https://127.0.0.1:9443/api/status"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

volumes:
  portainer_data:
```

```bash
docker compose -f portainer-stack.yml up -d
docker inspect --format='{{.State.Health.Status}}' portainer
```

> **Kiểm tra healthcheck trước khi tin nó.** Image Portainer thay đổi base image giữa các phiên bản, có bản không kèm `wget`. Chạy `docker exec portainer wget --version` một lần; nếu báo không tìm thấy lệnh thì bỏ khối `healthcheck` đi và giám sát cổng 9443 bằng collector `httpcheck` của Netdata thay thế. Một healthcheck luôn thất bại còn tệ hơn không có healthcheck, vì nó làm nhiễu toàn bộ bảng trạng thái.

### 7.1 Lần đăng nhập đầu

Portainer chỉ cho tạo tài khoản admin trong vài phút đầu sau khi container khởi động. Quá thời gian đó nó tự khoá vì lý do bảo mật, phải restart container để mở lại cửa sổ này.

### 7.2 Vì sao bind vào loopback

Container này mount `docker.sock`, tức là ai vào được Portainer thì gần như có quyền root trên host. Publish cổng 9443 ra mọi interface là mở một cánh cửa quản trị toàn host ra mạng.

Cách truy cập an toàn từ máy cá nhân, không cần mở thêm cổng nào:

```bash
ssh -L 9443:127.0.0.1:9443 user@gpu-node-01
# rồi mở https://127.0.0.1:9443 trên máy của bạn
```

Nếu nhiều người cần dùng thì đặt Portainer sau reverse proxy có TLS và giới hạn theo IP hoặc VPN, chứ đừng đổi binding thành `0.0.0.0`.

---

## 8. Stack vLLM — trái tim của hệ thống

Stack này gộp cả container vLLM lẫn gateway LiteLLM vào một file. Lý do ở mục 11.2: `depends_on` chỉ có hiệu lực trong cùng một file Compose.

```yaml
# vllm-stack.yml
services:
  vllm-qwen:
    image: vllm/vllm-openai:v0.10.1             # ví dụ — pin tag đã kiểm thử, xem 8.2
    container_name: vllm-qwen
    restart: unless-stopped
    stop_grace_period: 60s
    ports:
      - "127.0.0.1:8001:8000"                   # chỉ loopback, để Netdata scrape được
    environment:
      HUGGING_FACE_HUB_TOKEN: ${HF_TOKEN}
      VLLM_API_KEY: ${VLLM_API_KEY}
    volumes:
      - hf-cache:/root/.cache/huggingface
    ipc: host                                   # xem 8.3 — dùng cái này thì bỏ shm_size
    command: >
      --model Qwen/Qwen2.5-7B-Instruct
      --served-model-name qwen2.5-7b
      --host 0.0.0.0
      --port 8000
      --gpu-memory-utilization 0.85
      --max-model-len 8192
      --max-num-seqs 128
      --enable-prefix-caching
      --tensor-parallel-size 1
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8000/health || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 600s                        # thời gian tải và warm-up model, xem 8.4
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]
    mem_limit: 32g
    networks: [ai-backend]
    labels:
      mlops.role: inference
      mlops.model: qwen2.5-7b

volumes:
  hf-cache:
    external: true
  litellm-pgdata:                             # chưa service nào dùng ở bước này
                                              # PostgreSQL của LiteLLM ở mục 11.2 sẽ dùng

networks:
  ai-backend:
    external: true
  ai-edge:                                    # chưa service nào dùng ở bước này
    external: true                            # LiteLLM ở mục 11.2 sẽ nối vào
```

### 8.1 Vì sao vẫn publish cổng, nhưng chỉ vào loopback

Nguyên tắc chung là không publish cổng vLLM. Nhưng Netdata chạy `network_mode: host`, nên nó không vào được mạng `ai-backend` để gọi tên service. Nếu bỏ hẳn `ports`, collector `go.d/prometheus` ở mục 12.4 mất đường tới `/metrics`.

Bind vào `127.0.0.1` giải quyết cả hai vế: từ ngoài mạng không ai chạm tới được cổng 8001, còn tiến trình trên chính host — gồm Netdata và lệnh `curl` khi bạn debug — vẫn gọi được bình thường.

Kiểm tra lại binding sau khi deploy, đây là một dòng đáng đưa vào quy trình nghiệm thu:

```bash
ss -ltnp | grep -E '8001|4000|9443'
# đúng:  127.0.0.1:8001    sai:  0.0.0.0:8001  hoặc  :::8001
```

Một lưu ý nữa: vLLM chỉ áp API key cho các đường dẫn `/v1/*`. Hai endpoint `/health` và `/metrics` không bị chặn, nên healthcheck và collector chạy được mà không cần cấp key. Xác nhận lại sau khi bật key:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8001/metrics   # kỳ vọng 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8001/v1/models  # kỳ vọng 401
```

### 8.2 Pin phiên bản image

`:latest` là tag trôi. Hôm nay chạy tốt, tuần sau image được đẩy bản mới, một lần redeploy vô hại bỗng đổi cả engine bên dưới — và tham số dòng lệnh giữa các bản vLLM có thay đổi.

Quy tắc: pin theo tag bạn đã kiểm thử, và với môi trường thật thì pin theo digest để bất biến tuyệt đối.

```bash
# lấy digest của tag đang chạy
docker image inspect vllm/vllm-openai:v0.10.1 --format '{{index .RepoDigests 0}}'
```

```yaml
    image: vllm/vllm-openai@sha256:<digest-lấy-từ-lệnh-trên>
```

Áp dụng cho cả năm image trong bài: vLLM, LiteLLM, PostgreSQL, Portainer, Netdata. Con số phiên bản trong các khối YAML chỉ là ví dụ minh hoạ cú pháp — hãy thay bằng tag thật mà bạn đã chạy thử.

### 8.3 `ipc: host` và `shm_size` — chọn một, không dùng cả hai

Đây là chi tiết bị chép nhầm nhiều nhất trong các hướng dẫn về vLLM. Khi tensor parallel lớn hơn 1, các tiến trình worker của NCCL cần vùng nhớ chia sẻ đủ lớn. Có hai cách cấp:

| Cách | Ý nghĩa | Lưu ý |
|---|---|---|
| `ipc: host` | Container dùng chung IPC namespace với host, tức là dùng luôn `/dev/shm` của host | Khi đã đặt cái này thì `shm_size` **không còn tác dụng**. Kiểm tra `df -h /dev/shm` trên host phải đủ lớn |
| `shm_size: "16gb"` | Docker cấp riêng cho container một `/dev/shm` cỡ 16 GB | Cách ly tốt hơn, nên dùng khi không muốn container đụng vào IPC của host |

Đặt cả hai không gây lỗi, nhưng `shm_size` sẽ bị bỏ qua âm thầm và bạn tưởng mình đã cấu hình đúng. Trong bài này tôi chọn `ipc: host` cho triển khai một node. Xác nhận bằng:

```bash
docker exec vllm-qwen df -h /dev/shm
```

### 8.4 Vì sao `start_period` phải dài

Lần chạy đầu, vLLM phải tải hàng chục GB weight từ Hugging Face rồi mới build CUDA graph. Nếu `start_period` chỉ đặt 30 giây, Docker sẽ kết luận container không khoẻ và Portainer hiện trạng thái `unhealthy` màu cam, dù thực ra model đang tải bình thường.

Đặt 600 giây cho lần đầu. Sau khi weight đã nằm trong volume `hf-cache`, thời gian khởi động chỉ còn một đến hai phút, lúc đó có thể giảm xuống 180 giây.

Ngược lại, nếu một container hiện `unhealthy` kéo dài quá `start_period`, đó là tín hiệu thật, cần xem log ngay.

### 8.5 Nạp sẵn weight cho môi trường không có Internet

Chạy một lần trên máy có Internet, ghi thẳng vào volume dùng chung:

```bash
docker run --rm \
  -e HF_TOKEN="$HF_TOKEN" \
  -v hf-cache:/root/.cache/huggingface \
  python:3.12-slim \
  bash -c "pip install -q huggingface_hub && \
           huggingface-cli download Qwen/Qwen2.5-7B-Instruct"
```

Sau đó thêm `HF_HUB_OFFLINE: "1"` vào `environment` của container vLLM. Từ lúc này lớp serving không cần gọi ra Internet nữa, và bạn có thể bật `internal: true` cho mạng `ai-backend` như đã nói ở mục 5.5.

### 8.6 Giải thích các tham số quan trọng

| Tham số | Ý nghĩa và cách chọn |
|---|---|
| `--gpu-memory-utilization` | Tỉ lệ VRAM vLLM được phép chiếm. 0.85 đến 0.90 nếu GPU chỉ chạy một model; giảm còn 0.45 khi chia GPU cho hai container |
| `--max-model-len` | Độ dài context tối đa. Đặt đúng nhu cầu thật, vì mỗi token tăng thêm đều ăn KV cache theo mục 9.2 |
| `--max-num-seqs` | Số request chạy song song tối đa trong một batch. Cao thì throughput tốt nhưng TTFT xấu đi |
| `--enable-prefix-caching` | Cache lại phần prompt lặp lại. Rất đáng bật cho RAG và system prompt dài |
| `--tensor-parallel-size` | Số GPU dùng cho **một** model. Chỉ tăng khi model không vừa một GPU |
| `--served-model-name` | Tên model mà client nhìn thấy. Đặt tên ổn định để đổi model backend mà không phải sửa code client |
| `--quantization awq` hoặc `fp8` | Dùng khi VRAM eo hẹp; đổi lại chất lượng giảm nhẹ và cần checkpoint tương ứng |
| `--max-num-batched-tokens` | Trần token mỗi bước lập lịch. Giảm xuống nếu TTFT tăng đột biến khi có prompt rất dài |

---

## 9. Sizing — chọn tham số theo phần cứng

Phần lớn sự cố "chạy được trên máy tôi mà chết trên server" đến từ việc chọn ba tham số `--max-model-len`, `--max-num-seqs` và `--gpu-memory-utilization` bằng cảm tính. Mục này đưa ra cách tính.

### 9.1 VRAM cho weight

Ước lượng nhanh: **số tham số nhân với số byte mỗi tham số**.

| Model | FP16 / BF16 | 8-bit | 4-bit (AWQ, GPTQ) |
|---|---|---|---|
| 7–8B | ~15 GB | ~8 GB | ~5 GB |
| 14B | ~28 GB | ~15 GB | ~9 GB |
| 32B | ~64 GB | ~33 GB | ~19 GB |
| 70B | ~140 GB | ~70 GB | ~40 GB |

Đối chiếu với phần cứng thường gặp:

| GPU | VRAM | Chạy thoải mái | Chạy được nếu lượng tử hoá |
|---|---|---|---|
| RTX 4090 / A5000 | 24 GB | 7–8B FP16 | 14B 4-bit |
| A6000 / L40S | 48 GB | 14B FP16 | 32B 4-bit |
| A100 / H100 | 80 GB | 32B FP16 | 70B 4-bit |
| 2 × 24 GB, `--tensor-parallel-size 2` | 48 GB | 14B FP16 | 32B 4-bit |

### 9.2 VRAM cho KV cache — phần hay bị quên

Weight chỉ là phần tĩnh. Phần động là KV cache, tăng tuyến tính theo tổng số token đang giữ trong batch:

```
byte mỗi token = 2 × số_layer × số_KV_head × head_dim × số_byte_của_dtype
```

Ví dụ với Qwen2.5-7B-Instruct (28 layer, 4 KV head nhờ GQA, head_dim 128, BF16 tức 2 byte):

```
2 × 28 × 4 × 128 × 2 = 57.344 byte ≈ 56 KiB mỗi token
```

Một hội thoại dài đủ 8.192 token chiếm khoảng **458 MB** KV cache. Nghĩa là với 24 GB VRAM, sau khi trừ khoảng 15 GB cho weight, phần còn lại chỉ đủ cho khoảng 15 đến 18 hội thoại dài tối đa cùng lúc — chứ không phải 128 như giá trị `--max-num-seqs` gợi ý.

Điều đó không sai. `--max-num-seqs` là **trần**, không phải cam kết; vLLM sẽ preempt khi hết chỗ. Nhưng nó giải thích vì sao độ trễ đôi khi tăng vọt dù GPU utilization vẫn cao đẹp: bạn đang xem nhầm chỉ số, cái cần nhìn là `vllm:gpu_cache_usage_perc` ở mục 12.4.

Số layer, số KV head và head_dim đọc trong `config.json` của chính model bạn dùng, đừng chép số của bài này.

### 9.3 Quy trình chọn tham số

1. Đặt `--max-model-len` bằng đúng độ dài context nghiệp vụ cần, không lấy giá trị tối đa của model.
2. Đặt `--gpu-memory-utilization` là 0.90 nếu GPU độc quyền cho model này.
3. Khởi động, đọc dòng log của vLLM báo số block KV cache khả dụng và số token tương ứng.
4. Chia số token đó cho `--max-model-len` để ra số hội thoại dài tối đa chạy song song thật sự. Đặt `--max-num-seqs` quanh con số này.
5. Chạy tải thử, ghi lại TTFT và throughput làm baseline. Không có baseline thì sau này không ai biết hệ thống đang chậm đi hay vẫn bình thường.

---

## 10. Deploy stack bằng Portainer

### 10.1 Cách nhanh: Web editor

Vào **Stacks**, chọn **Add stack**, chọn **Web editor**, dán nội dung Compose. Kéo xuống mục **Environment variables**, khai `HF_TOKEN`, `VLLM_API_KEY`, `LITELLM_MASTER_KEY`. Bấm **Deploy the stack**.

Cách này hợp để thử nghiệm. Nhược điểm là cấu hình chỉ nằm trong cơ sở dữ liệu của Portainer, không ai review được, không có lịch sử thay đổi.

### 10.2 Cách chuẩn MLOps: Git repository

Đây là cách nên dùng cho môi trường thật, vì cấu hình hạ tầng được version hoá:

1. Đẩy file Compose lên Git repo, ví dụ đường dẫn `infra/vllm/vllm-stack.yml`.
2. Vào **Stacks**, chọn **Add stack**, chọn **Repository**, điền URL repo, branch và đường dẫn file Compose.
3. Bật **GitOps updates**, chọn *Polling* để Portainer định kỳ kiểm tra commit mới, hoặc *Webhook* để repo bắn tín hiệu ngay khi có commit.
4. Bật **Re-pull image** nếu muốn kéo image mới mỗi lần redeploy. Lưu ý: khi đã pin theo digest ở mục 8.2 thì tuỳ chọn này gần như không có tác dụng, và đó là điều mong muốn.
5. Khai secret ở mục **Environment variables** của Portainer, không đưa vào repo. Xem lại mục 6.3.

Kết quả: đổi model chỉ là một commit sửa `--model` và `--served-model-name`, review qua pull request, merge là hệ thống tự cập nhật. Không ai SSH vào server để sửa tay nữa. Đó chính là ranh giới giữa "chạy được" và "vận hành được".

### 10.3 Những thứ nên làm ngay trong Portainer

- **Đặt tên stack theo môi trường**: `vllm-prod`, `vllm-staging`. Portainer nhóm container theo stack nên danh sách sẽ gọn.
- **Dùng label** `mlops.role` và `mlops.model` để lọc nhanh trong Container list.
- **Bật Access control** nếu có nhiều người dùng: team dev chỉ được xem log, team platform mới được restart và remove.
- **Xem tab Stats** của container để biết CPU và RAM tức thời trước khi cần mở Netdata.

---

## 11. Nhiều model và gateway LiteLLM

### 11.1 Hai chiến lược chia GPU

**Chiến lược A — mỗi model một GPU** (khuyến nghị). Mỗi container gắn `device_ids: ["0"]`, `["1"]` và đặt `--gpu-memory-utilization 0.90`. Cách ly hoàn toàn, model này crash không ảnh hưởng model kia.

**Chiến lược B — hai model chung một GPU.** Cả hai container cùng `device_ids: ["0"]`, mỗi container `--gpu-memory-utilization 0.45`. Tiết kiệm phần cứng nhưng KV cache của mỗi model bị thu nhỏ, throughput giảm rõ khi tải cao. Theo cách tính ở mục 9.2, với GPU 24 GB thì mỗi model chỉ còn vài GB cho KV cache — đủ để demo, không đủ để phục vụ nhiều người.

Nói thẳng về giới hạn của chiến lược B: `--gpu-memory-utilization` là **thoả thuận, không phải hàng rào**. Không có ai ép buộc cả — một container cấu hình sai vẫn tràn sang phần của container kia, và bạn chỉ biết khi cái còn lại chết vì `CUDA out of memory`. Cách này chấp nhận được khi hai container do cùng một người quản, không chấp nhận được khi hai đội khác nhau dùng chung một GPU.

Cần chia GPU có ép buộc thật thì có hai đường, và cả hai đều nằm ngoài phạm vi bài này:

- **MIG** trên A100 và H100 — cắt GPU thành các phần độc lập ở mức phần cứng. Cách ly mạnh nhất, đổi lại chỉ vài kiểu cắt cố định và chỉ có trên dòng card đó.
- **[HAMi](https://project-hami.io/)** trên Kubernetes — chia theo dung lượng nhớ và theo lõi, chạy được trên card phổ thông. Nó chặn ở tầng thư viện bằng cách chèn vào lời gọi CUDA và NVML trong container, nên là ép buộc ở tầng phần mềm chứ không phải phần cứng, và đó là điều cần biết trước khi tin nó tuyệt đối.

### 11.2 Gateway LiteLLM

Thêm ba service này vào **cùng file** `vllm-stack.yml` ở mục 8. `depends_on` chỉ có hiệu lực trong phạm vi một file Compose; nếu tách LiteLLM ra stack riêng thì điều kiện `service_healthy` sẽ bị bỏ qua và gateway có thể khởi động khi vLLM chưa sẵn sàng.

```yaml
  vllm-llama:
    image: vllm/vllm-openai:v0.10.1             # ví dụ — pin cùng phiên bản với service trên
    container_name: vllm-llama
    restart: unless-stopped
    stop_grace_period: 60s
    ports:
      - "127.0.0.1:8002:8000"
    environment:
      HUGGING_FACE_HUB_TOKEN: ${HF_TOKEN}
      VLLM_API_KEY: ${VLLM_API_KEY}
    volumes:
      - hf-cache:/root/.cache/huggingface
    ipc: host
    command: >
      --model meta-llama/Llama-3.1-8B-Instruct
      --served-model-name llama3.1-8b
      --host 0.0.0.0
      --port 8000
      --gpu-memory-utilization 0.85
      --max-model-len 8192
      --max-num-seqs 128
      --enable-prefix-caching
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8000/health || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 600s
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["1"]
              capabilities: [gpu]
    mem_limit: 32g
    networks: [ai-backend]
    labels:
      mlops.role: inference
      mlops.model: llama3.1-8b

  litellm-db:
    image: postgres:16.4-alpine                     # ví dụ — pin tag đã kiểm thử
    container_name: litellm-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: litellm
      POSTGRES_USER: litellm
      POSTGRES_PASSWORD: ${LITELLM_DB_PASSWORD}
    volumes:
      - litellm-pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U litellm -d litellm"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    mem_limit: 1g
    cpus: 1.0
    pids_limit: 200
    security_opt:
      - no-new-privileges:true
    networks: [ai-backend]                          # không publish cổng nào, xem 11.5
    labels:
      mlops.role: gateway-store

  litellm:
    image: ghcr.io/berriai/litellm:v1.55.8-stable   # ví dụ — pin tag đã kiểm thử
    container_name: litellm
    restart: unless-stopped
    ports:
      - "127.0.0.1:4000:4000"                       # reverse proxy đứng trước, xem 14.2
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY}
      VLLM_API_KEY: ${VLLM_API_KEY}
      DATABASE_URL: postgresql://litellm:${LITELLM_DB_PASSWORD}@litellm-db:5432/litellm
    volumes:
      - ./litellm-config.yaml:/app/config.yaml:ro
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    healthcheck:
      test: ["CMD-SHELL",
             "python -c \"import urllib.request; urllib.request.urlopen('http://127.0.0.1:4000/health/liveliness')\" || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 60s
    depends_on:
      vllm-qwen:
        condition: service_healthy
      vllm-llama:
        condition: service_healthy
      litellm-db:
        condition: service_healthy
    mem_limit: 1g
    cpus: 1.0
    pids_limit: 200
    security_opt:
      - no-new-privileges:true
    networks: [ai-edge, ai-backend]
    labels:
      mlops.role: gateway
```

Khối trên là phần **thêm vào** `vllm-stack.yml`, nên `litellm-pgdata` phải khai trong mục `volumes:` đã có sẵn từ mục 8, đừng tạo mục `volumes:` thứ hai — YAML chỉ nhận khoá cuối cùng và bạn sẽ mất `hf-cache` mà không có cảnh báo nào.

Healthcheck của LiteLLM dùng `python` thay vì `curl` vì image dựa trên Python và không chắc có sẵn `curl`. Vẫn nên xác nhận một lần:

```bash
docker exec litellm python -c "print('ok')"
docker inspect --format='{{.State.Health.Status}}' litellm
```

LiteLLM nối vào cả hai mạng là có chủ đích: `ai-backend` để gọi vLLM, `ai-edge` để reverse proxy gọi vào. Nó là điểm duy nhất bắc cầu giữa hai vùng.

### 11.3 File cấu hình LiteLLM

```yaml
# litellm-config.yaml
model_list:
  - model_name: qwen2.5-7b
    litellm_params:
      model: openai/qwen2.5-7b
      api_base: http://vllm-qwen:8000/v1
      api_key: os.environ/VLLM_API_KEY
  - model_name: llama3.1-8b
    litellm_params:
      model: openai/llama3.1-8b
      api_base: http://vllm-llama:8000/v1
      api_key: os.environ/VLLM_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
  store_prompts_in_spend_logs: false      # mặc định an toàn, xem 11.4
  maximum_spend_logs_retention_period: 30d
  maximum_spend_logs_retention_interval: 24h

litellm_settings:
  drop_params: true
  request_timeout: 600
  turn_off_message_logging: true          # không đẩy nội dung prompt ra callback
  redact_user_api_key_info: true
```

> **File này phải nằm cạnh file Compose trong Git.** LiteLLM mount nó bằng đường dẫn tương đối `./litellm-config.yaml`, mà đường dẫn tương đối được tính từ thư mục chứa file Compose. Deploy bằng **Repository** thì đúng, vì Portainer clone cả repo nên hai file nằm cạnh nhau. Deploy bằng **Web editor** ở mục 10.1 thì hỏng, vì chỉ có nội dung Compose được dán vào, không có file config đi kèm — khi đó Docker tạo một thư mục rỗng đúng chỗ đó và LiteLLM khởi động lỗi. File này không chứa giá trị bí mật nào, chỉ tham chiếu biến qua `os.environ`, nên commit được an toàn.

Bốn khoá liên quan tới ghi vết — `store_prompts_in_spend_logs`, `maximum_spend_logs_retention_period`, `turn_off_message_logging`, `redact_user_api_key_info` — giải thích ở mục 11.4 và 11.5. Tên khoá của LiteLLM có thay đổi giữa các phiên bản, nên sau khi pin tag hãy đối chiếu lại với [trang config settings](https://docs.litellm.ai/docs/proxy/config_settings) của đúng phiên bản đó. Một khoá bị gõ sai tên sẽ **bị bỏ qua im lặng**, và với khoá che dữ liệu thì im lặng nghĩa là dữ liệu vẫn được ghi.

`api_base` trỏ vào **tên service** trên mạng `ai-backend`, không phải `127.0.0.1`. Đây là khác biệt so với cấu hình scrape của Netdata ở mục 12.4, và là điểm hay gây nhầm: LiteLLM là container trong mạng Docker, Netdata là tiến trình trên host.

Gọi thử qua gateway:

```bash
curl http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5-7b","messages":[{"role":"user","content":"Xin chào"}]}'
```

### 11.4 Ghi vết request — thứ metric không trả lời được

Mục 12 cho bạn **metric**: tổng hợp theo thời gian, biết hệ thống đang chậm. Mục này cho bạn **trace**: bản ghi từng request, biết *request nào* chậm và *ai* gọi nó. Hai thứ khác nhau và không thay thế nhau. Khi TTFT trung bình tăng gấp đôi, metric nói "có chuyện", chỉ trace mới nói được chuyện đó đến từ một đội đang chạy batch với prompt 8.000 token.

LiteLLM là nơi đúng để đặt, vì nó là điểm duy nhất mọi request đi qua. Nhưng bảng ghi vết của nó nằm trong PostgreSQL, nên **không có `DATABASE_URL` thì không có gì được ghi lại** — đó là lý do mục 11.2 thêm service `litellm-db`.

Cùng một database này cũng là thứ làm cho **virtual key và quota** hoạt động. Không có nó, `/key/generate` không dùng được và bạn chỉ còn đúng một `LITELLM_MASTER_KEY` dùng chung cho tất cả — không tách được hạn mức theo đội, không thu hồi được key của riêng một ứng dụng.

Sau khi stack lên, kiểm tra bảng đã được tạo:

```bash
docker exec litellm-db psql -U litellm -d litellm -c '\dt' | grep -i spend
```

Gọi vài request qua gateway rồi xem bản ghi:

```bash
docker exec litellm-db psql -U litellm -d litellm -c \
  'SELECT "startTime", model, "user", total_tokens, spend FROM "LiteLLM_SpendLogs" ORDER BY "startTime" DESC LIMIT 5;'
```

Tạo key riêng cho một đội, kèm hạn mức:

```bash
curl -X POST http://127.0.0.1:4000/key/generate \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"models":["qwen2.5-7b"],"max_budget":50,"budget_duration":"30d","metadata":{"team":"crm"}}'
```

### 11.5 Ba mức ghi vết và cái giá của mức cao nhất

Đây là quyết định về chính sách dữ liệu, không phải quyết định kỹ thuật. Chọn nhầm mức là tự tay phá lý do số một khiến bạn tự chạy LLM.

| Mức | Ghi lại gì | Trả lời được câu hỏi nào | Rủi ro |
|---|---|---|---|
| **0** — không DB | Không gì cả, chỉ log stdout của container | Gần như không | Không có gì để lộ, cũng không có gì để điều tra |
| **1** — metadata (khuyến nghị) | Thời điểm, model, key nào gọi, số token, độ trễ, thành công hay lỗi | Ai dùng nhiều, request nào chậm, chi phí theo đội, lỗi tăng từ lúc nào | Thấp — không có nội dung hội thoại |
| **2** — toàn văn | Thêm nguyên prompt và câu trả lời | Vì sao model trả lời sai, tái hiện lại lỗi, làm dữ liệu đánh giá | Cao — bạn vừa tạo một kho chứa đúng thứ dữ liệu nhạy cảm mà bạn tự chạy LLM để nó không ra ngoài |

Cấu hình ở mục 11.3 đặt sẵn **mức 1**: `store_prompts_in_spend_logs: false` và `turn_off_message_logging: true`. Đây là mặc định nên giữ.

Nếu thật sự cần mức 2, phải quyết ba việc **trước khi** bật, không phải sau:

1. **Thời hạn xoá.** `maximum_spend_logs_retention_period` trong mục 11.3 đặt 30 ngày. Không đặt thì bảng phình vô hạn và bạn đang giữ hội thoại của người dùng vĩnh viễn.
2. **Ai được đọc.** Bảng này nằm trong PostgreSQL, không có phân quyền theo cột. Ai vào được database là đọc được mọi hội thoại của mọi người.
3. **Có phải thông báo cho người dùng không.** Câu này thường không phải câu hỏi kỹ thuật. Hỏi bộ phận pháp chế trước, đừng hỏi sau.

> **Kiểm tra thật, đừng tin cờ cấu hình.** Đã từng có lỗi trong LiteLLM khi bật đồng thời `turn_off_message_logging: true` và `store_prompts_in_spend_logs: true`: câu trả lời được che đúng, nhưng **prompt của người dùng vẫn nằm nguyên văn** trong trường `proxy_server_request` thuộc cột `metadata` của bảng `LiteLLM_SpendLogs`. Lỗi này đã được vá, nhưng bài học thì không hết hạn: cờ che dữ liệu là thứ phải tự kiểm chứng trên đúng phiên bản bạn pin, chứ không phải thứ để tin.

```bash
docker exec litellm-db psql -U litellm -d litellm -c \
  'SELECT metadata FROM "LiteLLM_SpendLogs" ORDER BY "startTime" DESC LIMIT 1;' | grep -i "redacted\|messages"
```

Gọi một request có chuỗi dễ nhận biết, ví dụ `"content":"CANARY-12345"`, rồi tìm lại chuỗi đó trong database. Nếu thấy nó, cờ che của bạn không hoạt động:

```bash
docker exec litellm-db psql -U litellm -d litellm -c \
  "SELECT count(*) FROM \"LiteLLM_SpendLogs\" WHERE metadata::text LIKE '%CANARY-12345%';"
# kỳ vọng ở mức 1: 0
```

---

## 12. Netdata — lớp quan sát

### 12.1 Triển khai agent

Deploy như một stack riêng trong Portainer:

```yaml
# netdata-stack.yml
services:
  netdata:
    image: netdata/netdata:v1.47.5              # ví dụ — pin tag đã kiểm thử
    container_name: netdata
    hostname: ${NETDATA_HOSTNAME}
    restart: unless-stopped
    pid: host
    network_mode: host
    runtime: nvidia                             # để Netdata thấy nvidia-smi, xem 5.4
    environment:
      NVIDIA_VISIBLE_DEVICES: all
      NVIDIA_DRIVER_CAPABILITIES: utility
    cap_add:
      - SYS_PTRACE
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined
    mem_limit: 2g
    volumes:
      - netdataconfig:/etc/netdata
      - netdatalib:/var/lib/netdata
      - netdatacache:/var/cache/netdata
      - /:/host/root:ro,rslave
      - /etc/passwd:/host/etc/passwd:ro
      - /etc/group:/host/etc/group:ro
      - /etc/localtime:/etc/localtime:ro
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /etc/os-release:/host/etc/os-release:ro
      - /var/log:/host/var/log:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro

volumes:
  netdataconfig:
  netdatalib:
  netdatacache:
```

Image Netdata đã khai báo sẵn `HEALTHCHECK` bên trong Dockerfile, nên không cần thêm khối `healthcheck` vào Compose. Xác nhận một lần cho chắc:

```bash
docker inspect --format='{{json .Config.Healthcheck}}' netdata
docker inspect --format='{{.State.Health.Status}}' netdata
```

Nếu lệnh đầu trả về `null` thì image bạn dùng không có sẵn, khi đó tự thêm:

```yaml
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:19999/api/v1/info || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 30s
```

Mở dashboard sẽ thấy ngay CPU, RAM, disk I/O, network, và mục **Docker containers** với biểu đồ cgroup riêng cho từng container vLLM, không cần cấu hình gì thêm. Mount `docker.sock` ở chế độ `ro` là để Netdata dịch container ID dài thành tên dễ đọc, `vllm-qwen` thay vì `a3f9c1...`.

### 12.2 Giới hạn Netdata chỉ nghe trên loopback

Vì dùng `network_mode: host`, cổng 19999 mở trên **mọi interface** và Docker không chặn được. Netdata bản tự host mặc định không có xác thực, nên đây là một dashboard công khai toàn bộ chỉ số hệ thống của bạn. Phải xử lý một trong hai cách.

Cách thứ nhất, sửa cấu hình để chỉ nghe loopback:

```bash
docker exec -it netdata edit-config netdata.conf
```

```ini
[web]
    bind to = 127.0.0.1
```

```bash
docker restart netdata
ss -ltnp | grep 19999      # phải ra 127.0.0.1:19999
```

Truy cập từ máy cá nhân qua SSH tunnel giống mục 7.2. Cách thứ hai là giữ nguyên binding nhưng chặn ở firewall và đặt sau reverse proxy có xác thực. Chọn cách nào cũng được, nhưng đừng bỏ qua mục này.

### 12.3 Bật giám sát GPU

Netdata có collector `nvidia_smi`. Với `runtime: nvidia` như trên, collector sẽ tự phát hiện. Nếu chưa thấy biểu đồ GPU:

```bash
docker exec -it netdata edit-config go.d/nvidia_smi.conf
```

```yaml
jobs:
  - name: nvidia_smi
    binary_path: /usr/bin/nvidia-smi
    update_every: 5
```

Chỉ số cần theo dõi: **GPU utilization**, **memory used**, **temperature**, **power draw**. Nhiệt độ chạm ngưỡng throttle là nguyên nhân số một khiến throughput tụt mà log vLLM không báo gì cả.

### 12.4 Scrape metric của vLLM

Đây là bước biến Netdata từ giám sát hạ tầng thành giám sát MLOps thật sự.

```bash
docker exec -it netdata edit-config go.d/prometheus.conf
```

```yaml
jobs:
  - name: vllm_qwen
    url: http://127.0.0.1:8001/metrics
    update_every: 5
    selector:
      allow:
        - vllm:*

  - name: vllm_llama
    url: http://127.0.0.1:8002/metrics
    update_every: 5
    selector:
      allow:
        - vllm:*
```

URL dùng `127.0.0.1` chứ không phải tên service, vì Netdata chạy trên host network. Đây chính là lý do mục 8.1 giữ lại phần `ports` bind loopback.

LiteLLM cũng xuất được metric ở đúng định dạng này, và đây là tầng duy nhất nhìn thấy **ai** đang gọi. Bật trong `litellm-config.yaml`:

```yaml
litellm_settings:
  callbacks: ["prometheus"]
```

Rồi thêm một job nữa vào cùng file `go.d/prometheus.conf`:

```yaml
  - name: litellm
    url: http://127.0.0.1:4000/metrics
    update_every: 5
    # bearer_token_file: /etc/netdata/litellm-token   # bản LiteLLM mới yêu cầu xác thực
    selector:
      allow:
        - litellm_*
```

Từ một phiên bản LiteLLM trở đi, `/metrics` yêu cầu API key. Nếu job báo 401, ghi key vào một file rồi trỏ `bearer_token_file` vào đó — collector `go.d/prometheus` nhận cả `bearer_token_file`, `username`/`password` lẫn `headers`. Đối chiếu tài liệu collector của đúng bản Netdata bạn dùng.

Cái này bổ sung cho nhóm `vllm:*` chứ không thay thế: `vllm:*` cho biết **GPU đang chịu gì**, `litellm_*` cho biết **ai gây ra chuyện đó** — token và chi phí theo từng key, độ trễ và tỉ lệ lỗi theo từng model, trạng thái fallback.

Restart rồi kiểm tra collector đã chạy:

```bash
docker restart netdata
docker exec -it netdata bash -c "cd /usr/libexec/netdata/plugins.d && ./go.d.plugin -d -m prometheus"
```

**Các metric của vLLM đáng quan tâm nhất:**

| Metric | Đọc như thế nào |
|---|---|
| `vllm:num_requests_running` | Số request đang sinh token. So với `--max-num-seqs` để biết đã bão hoà chưa |
| `vllm:num_requests_waiting` | Số request nằm chờ. Lớn hơn 0 kéo dài nghĩa là thiếu công suất, cần thêm replica hoặc GPU |
| `vllm:gpu_cache_usage_perc` | Tỉ lệ KV cache đã dùng. Chạm gần 1.0 thì request bắt đầu bị preempt, độ trễ tăng vọt. Đây là chỉ số quan trọng nhất của cả bảng |
| `vllm:time_to_first_token_seconds` | TTFT, chỉ số người dùng cảm nhận trực tiếp nhất |
| `vllm:time_per_output_token_seconds` | TPOT, quyết định cảm giác chữ chạy nhanh hay chậm |
| `vllm:e2e_request_latency_seconds` | Độ trễ toàn trình, dùng cho SLO |
| `vllm:request_success_total` | Đếm request thành công; so với tổng request để suy ra tỉ lệ lỗi |

### 12.5 Đặt cảnh báo

```bash
docker exec -it netdata edit-config health.d/vllm.conf
```

```ini
 template: vllm_queue_backlog
       on: prometheus_vllm_num_requests_waiting
    class: Workload
     type: Computing
component: vLLM
   lookup: average -2m unaligned
    every: 30s
     warn: $this > 5
     crit: $this > 20
    delay: down 5m
     info: So request dang cho trong hang doi vLLM
       to: sysadmin

 template: vllm_kv_cache_pressure
       on: prometheus_vllm_gpu_cache_usage_perc
    class: Utilization
     type: Computing
component: vLLM
   lookup: average -1m unaligned
    every: 20s
     warn: $this > 0.85
     crit: $this > 0.95
    delay: down 5m
     info: Muc su dung KV cache tren GPU
       to: sysadmin
```

Trường `info` để không dấu là có chủ đích: nội dung này đi vào tiêu đề thông báo và một số kênh chat hiển thị lỗi phông với ký tự Unicode.

Gửi cảnh báo ra Telegram, Discord hoặc Slack:

```bash
docker exec -it netdata edit-config health_alarm_notify.conf
```

Điền `SEND_TELEGRAM="YES"`, `TELEGRAM_BOT_TOKEN`, `DEFAULT_RECIPIENT_TELEGRAM` rồi `docker restart netdata`. Sau đó **bắn thử một cảnh báo giả** để chắc chắn đường thông báo thông suốt — một alarm không gửi được đúng bằng không có alarm:

```bash
docker exec -it netdata /usr/libexec/netdata/plugins.d/alarm-notify.sh test
```

### 12.6 Ba tín hiệu, ba nơi đọc — Prometheus không chứa log và trace

Đây là chỗ nhầm phổ biến nhất khi nói về observability, nên nói rõ trước khi sang mục sau.

| Tín hiệu | Là gì | Đọc ở đâu trong bài này | Trả lời câu hỏi |
|---|---|---|---|
| **Metric** | Số theo thời gian, đã tổng hợp | Netdata, mục 12.4 | Hệ thống có đang chậm không |
| **Log** | Dòng chữ do tiến trình in ra | `docker logs`, Portainer, mục 13.1 | Container chết vì lỗi gì |
| **Trace** | Bản ghi từng request | Bảng `LiteLLM_SpendLogs`, mục 11.4 | Request nào chậm và ai gọi nó |

**Prometheus chỉ giữ tín hiệu thứ nhất.** Nó là cơ sở dữ liệu chuỗi thời gian cho số, không phải nơi chứa log hay trace. Lý do không phải là thiếu tính năng mà là kiến trúc: mỗi tổ hợp nhãn khác nhau tạo ra một chuỗi riêng, nên nhét `request_id` hay nội dung prompt vào nhãn sẽ làm số chuỗi nổ theo số request và giết chết cả hệ thống. Đây gọi là vấn đề cardinality, và nó là lý do ba tín hiệu luôn cần ba loại kho khác nhau.

Nói cách khác: dù bạn có dựng Prometheus theo mục 12.7 thì vẫn **không** đọc được trace và log ở đó. Muốn gom trace về một chỗ thì cần Tempo, Jaeger hoặc Langfuse; muốn gom log thì cần Loki hoặc Elasticsearch. Ở quy mô một đến hai node, ba nơi đọc riêng là chấp nhận được và mình chọn như vậy có ý thức. Khi nào thấy phiền vì phải nhảy qua lại ba chỗ, đó là lúc dựng một OpenTelemetry collector đứng giữa — LiteLLM có sẵn callback `otel` để đẩy trace vào đó.

### 12.7 Khi nào nên đổi sang Prometheus và Grafana

Với quy mô một đến vài node GPU, Netdata đã bao trọn: thu thập, lưu trữ nhiều tầng bằng dbengine, dashboard tự sinh, và alarm engine. Bạn tiết kiệm được ba container và toàn bộ công sức viết dashboard.

Nên cân nhắc bổ sung Prometheus khi rơi vào một trong các trường hợp:

- Cần lưu trữ tập trung dài hạn cho hàng chục node trở lên.
- Cần truy vấn PromQL phức tạp, hoặc recording rule để tính SLO.
- Đã có sẵn hệ thống Grafana dùng chung toàn công ty và không muốn thêm một nơi xem chỉ số nữa.

Ngay cả khi đó, Netdata vẫn giữ vai trò agent thu thập và xuất dữ liệu ra Prometheus qua exporting engine, không cần gỡ bỏ.

---

## 13. Vận hành hằng ngày

### 13.1 Đọc trạng thái trong Portainer

Cột **State** trong Container list là công cụ chẩn đoán nhanh nhất:

- `running` màu xanh, không kèm chữ healthy — container sống nhưng **chưa khai báo healthcheck**. Nên bổ sung, vì bạn không biết tiến trình bên trong có thực sự phục vụ được không.
- `healthy` — healthcheck đang trả về mã 0. Đây là trạng thái mục tiêu cho mọi container inference.
- `unhealthy` màu cam — healthcheck thất bại liên tiếp đủ số `retries`. Quy trình xử lý theo thứ tự: xem log, thử gọi endpoint từ bên trong container, kiểm tra dependency.

```bash
docker inspect --format='{{json .State.Health}}' vllm-qwen | jq
docker logs --tail 200 vllm-qwen
```

### 13.2 Đổi model không gây gián đoạn

Vì `--served-model-name` tách rời khỏi `--model`, bạn có thể làm blue-green ở mức đơn giản nhất:

1. Deploy container mới `vllm-qwen-v2` với model mới, dùng `served-model-name` tạm thời khác.
2. Chờ healthcheck chuyển `healthy` và chạy vài request kiểm thử.
3. Sửa `api_base` trong `litellm-config.yaml` trỏ sang container mới, reload gateway.
4. Theo dõi TTFT trên Netdata khoảng 15 phút, so với baseline đã ghi ở mục 9.3.
5. Gỡ container cũ.

Nguyên tắc xuyên suốt: không bao giờ có khoảng thời gian không có model nào phục vụ.

### 13.3 Backup những gì

| Đối tượng | Cách backup |
|---|---|
| File Compose và `litellm-config.yaml` | Nằm trong Git, đã xong |
| `portainer_data` | `docker run --rm -v portainer_data:/data -v "$PWD":/backup alpine tar czf /backup/portainer.tgz /data` |
| `netdataconfig` và `netdatalib` | Tương tự, chứa cấu hình collector, alarm và lịch sử metric |
| `.env` trên server | Backup riêng vào nơi quản lý secret, không để chung với backup hạ tầng |
| `litellm-pgdata` | `docker exec litellm-db pg_dump -U litellm litellm \| gzip > litellm-$(date +%F).sql.gz` — chứa virtual key, hạn mức và toàn bộ bản ghi vết ở mục 11.4 |
| `hf-cache` | Không bắt buộc, tải lại được; nhưng nên giữ để tránh tải lại hàng chục GB |

### 13.4 Nhịp kiểm tra định kỳ

| Tần suất | Việc cần làm |
|---|---|
| Hàng ngày | Liếc trạng thái `healthy` của sáu container và biểu đồ nhiệt độ GPU |
| Hàng tuần | So TTFT và throughput với baseline; xem có alarm nào lặp lại nhiều lần |
| Hàng tháng | Quét image bằng Trivy theo mục 14.4, cân nhắc nâng tag đã pin |
| Hàng quý | Diễn tập khôi phục: dựng lại toàn bộ stack từ Git và backup volume trên một máy sạch |

Mục cuối cùng là mục hay bị bỏ nhất và cũng là mục duy nhất chứng minh được rằng backup của bạn thật sự dùng được.

---

## 14. Bảo mật

### 14.1 Bề mặt mạng

- **Không cổng nào bind vào `0.0.0.0`.** Cả bốn dịch vụ trong bài đều bind `127.0.0.1`, trừ Netdata phải xử lý riêng theo mục 12.2 vì chạy host network.
- **vLLM không expose ra ngoài host.** Client đi qua gateway; các container gọi nhau qua `ai-backend` bằng tên service.
- **PostgreSQL của LiteLLM không publish cổng nào**, kể cả loopback. Nó chỉ cần được LiteLLM gọi qua mạng `ai-backend`; muốn truy vấn thì dùng `docker exec` như mục 11.4.
- **Luôn đặt `VLLM_API_KEY`.** Một endpoint vLLM mở là một GPU miễn phí cho người lạ.
- Dòng kiểm tra nên đưa vào quy trình nghiệm thu:

```bash
ss -ltnp | grep -E '8001|8002|4000|9443|19999'
```

### 14.2 Reverse proxy và TLS

Portainer, Netdata và LiteLLM đều cần đứng sau một reverse proxy có TLS nếu phải cho nhiều người truy cập. Reverse proxy nằm ở mạng `ai-edge`, giới hạn theo IP hoặc chỉ mở trong VPN. Không dịch vụ nào trong bài này được thiết kế để phơi trực tiếp ra Internet.

### 14.3 Quyền của container

- `no-new-privileges:true` cho LiteLLM và Portainer.
- Giới hạn `mem_limit`, `cpus`, `pids_limit` để một container lỗi không kéo sập cả node. Riêng container vLLM chỉ đặt `mem_limit`, cố tình không đặt `cpus`: tokenize, lập lịch batch và sao chép tensor sang GPU đều chạy trên CPU, siết `cpus` ở đây làm TTFT xấu đi mà không đổi lại được gì về an toàn — VRAM mới là tài nguyên cần giới hạn, và `--gpu-memory-utilization` đã làm việc đó.
- Không dùng `privileged: true` ở bất kỳ đâu.
- Netdata **buộc** phải có `SYS_PTRACE`, `SYS_ADMIN` và `apparmor:unconfined` để đọc được namespace của tiến trình khác. Đây là đánh đổi có ý thức: bạn cấp cho agent giám sát quyền rất cao trên host. Nếu tổ chức không chấp nhận, hãy chạy Netdata trực tiếp trên host thay vì trong container, hoặc dùng bộ collector hẹp hơn.
- Portainer mount `docker.sock` nên tương đương quyền root trên host. Đối xử với tài khoản Portainer nghiêm ngặt như tài khoản root: bật xác thực hai lớp, phân quyền theo team, rà soát định kỳ.

### 14.4 Quét image

```bash
trivy image --severity HIGH,CRITICAL vllm/vllm-openai:v0.10.1
```

Đừng kỳ vọng con số không. Image vLLM dựng trên nền CUDA rất lớn và luôn có CVE mức HIGH tồn đọng ở các thư viện hệ thống. Mục tiêu của bước này không phải là sạch tuyệt đối, mà là **biết mình đang mang theo những gì** và phát hiện khi một bản nâng cấp làm tình hình xấu đi đột ngột. Lưu kết quả quét theo từng lần nâng tag để so sánh.

### 14.5 Secret

Bản ghi vết ở mục 11.5 cũng là dữ liệu nhạy cảm: nếu bật lưu toàn văn prompt, database của LiteLLM trở thành nơi tập trung đúng thứ dữ liệu mà bạn tự chạy LLM để giữ trong nhà. Đặt thời hạn xoá và giới hạn quyền đọc trước khi bật, đừng để sau.

Nhắc lại mục 6 vì đây là chỗ hay hỏng nhất: `.env` không bao giờ vào Git, `.env.example` luôn để giá trị rỗng, secret khi deploy bằng Portainer thì khai trong UI. Token đã lỡ đẩy lên remote phải thu hồi chứ không chỉ xoá.

---

## 15. Checklist nghiệm thu

Đủ 19 mục dưới đây thì hệ thống đạt mức "vận hành được", không chỉ "chạy được".

**Cấu hình và triển khai**

- [ ] File Compose nằm trong Git, deploy qua Portainer GitOps, không ai sửa tay trên server
- [ ] Mọi image đều pin theo tag đã kiểm thử, môi trường production pin theo digest
- [ ] Model weight nằm trên volume riêng, không nằm trong lớp image
- [ ] `--served-model-name` ổn định, tách khỏi đường dẫn model thật
- [ ] Có `.env.example` trong repo và `.env` thật nằm ngoài Git

**Độ tin cậy**

- [ ] Cả sáu service đều có healthcheck và đều đã thực sự đạt trạng thái `healthy` một lần
- [ ] `start_period` của container inference đủ dài cho lần tải model đầu tiên
- [ ] Gateway khởi động sau lớp serving nhờ `depends_on` với `condition: service_healthy`
- [ ] Mọi service có `mem_limit`; service không phải inference có thêm `cpus` và `pids_limit`
- [ ] Có quy trình đổi model theo kiểu blue-green, đã diễn tập ít nhất một lần

**Bảo mật**

- [ ] Không cổng nào của vLLM, LiteLLM, Portainer, Netdata mở trực tiếp ra Internet
- [ ] `VLLM_API_KEY` đã bật, `curl` vào `/v1/models` không kèm key trả về 401
- [ ] Netdata đã giới hạn binding hoặc đã có xác thực đứng trước
- [ ] Đã quyết định rõ mức ghi vết theo mục 11.5, và nếu lưu toàn văn prompt thì đã đặt thời hạn xoá
- [ ] Đã quét image bằng Trivy và lưu lại kết quả làm mốc so sánh

**Quan sát**

- [ ] Netdata thu được đồng thời metric hạ tầng, metric GPU và nhóm `vllm:*`
- [ ] Có alarm cho `num_requests_waiting` và `gpu_cache_usage_perc`, và đã bắn thử thành công ra kênh chat
- [ ] Đã ghi lại baseline TTFT và throughput ở mức tải bình thường
- [ ] Bảng `LiteLLM_SpendLogs` có bản ghi sau khi gọi thử, và virtual key tạo được bằng `/key/generate`

---

## 16. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| Container `unhealthy` ngay sau khi deploy | `start_period` quá ngắn so với thời gian tải model | Tăng lên 600s, xem log để xác nhận đang tải weight |
| `CUDA out of memory` lúc khởi động | `--gpu-memory-utilization` hoặc `--max-model-len` quá lớn | Giảm `--max-model-len` trước, sau đó mới giảm utilization. Tính lại theo mục 9.2 |
| Crash khi `--tensor-parallel-size` lớn hơn 1 | Thiếu vùng nhớ chia sẻ | Đặt `ipc: host`, kiểm tra `/dev/shm` của host bằng `df -h /dev/shm`. Xem mục 8.3 |
| Đặt `shm_size` rồi mà vẫn crash | Đã đặt `ipc: host` nên `shm_size` bị bỏ qua | Bỏ một trong hai, mục 8.3 |
| Throughput tụt dần theo thời gian | GPU throttle vì nhiệt, hoặc KV cache đầy gây preempt | Xem chart nhiệt độ và `vllm:gpu_cache_usage_perc` trên Netdata |
| Độ trễ tăng vọt nhưng GPU utilization vẫn cao | Đang preempt vì hết KV cache, không phải thiếu năng lực tính toán | Giảm `--max-model-len` hoặc `--max-num-seqs`, xem mục 9.2 |
| Netdata không thấy biểu đồ GPU | Container không có runtime NVIDIA | Thêm `runtime: nvidia` và biến `NVIDIA_VISIBLE_DEVICES`, mục 12.1 |
| Netdata không có chart `vllm:*` | Sai URL trong `go.d/prometheus.conf`, hoặc container vLLM đã bỏ phần `ports` | Netdata chạy host network nên phải scrape qua `127.0.0.1`, xem mục 8.1 và 12.4 |
| Tên container hiện dạng hash trong Netdata | Chưa mount `docker.sock` | Thêm mount ở chế độ `ro` rồi restart |
| LiteLLM báo lỗi kết nối tới vLLM | `api_base` trỏ vào `127.0.0.1` thay vì tên service | Trong mạng Docker phải dùng `http://vllm-qwen:8000/v1`, mục 11.3 |
| Stack chạy tay thì được, deploy bằng Portainer Git thì thiếu biến | Portainer không đọc `.env` trên server | Khai biến trong mục Environment variables của stack, mục 6.3 |
| Bảng `LiteLLM_SpendLogs` trống dù đã gọi request | Thiếu `DATABASE_URL`, hoặc `disable_spend_logs` đang bật | Kiểm tra biến môi trường của container `litellm`, xem mục 11.4 |
| `/key/generate` trả lỗi | LiteLLM chưa nối được PostgreSQL | Virtual key cần database, không chạy được ở chế độ không DB, mục 11.4 |
| Tìm thấy nguyên văn prompt trong database dù đã bật cờ che | Cờ che không phủ hết mọi trường, tuỳ phiên bản | Chạy phép thử chuỗi canary ở mục 11.5 trên đúng tag bạn pin |
| Portainer luôn `unhealthy` dù dashboard vẫn vào được | Image không có `wget` nên healthcheck luôn thất bại | Kiểm tra bằng `docker exec portainer wget --version`, xử lý theo mục 7 |

---

## 17. Tài liệu tham khảo

| Nguồn | Dùng để tra |
|---|---|
| [docs.vllm.ai](https://docs.vllm.ai/) | Tham số dòng lệnh, API tương thích OpenAI, danh sách metric |
| [docs.litellm.ai](https://docs.litellm.ai/) | Cấu hình `model_list`, quản lý key và quota |
| [docs.litellm.ai — Logging](https://docs.litellm.ai/docs/proxy/logging) | Callback, `turn_off_message_logging`, các tuỳ chọn che dữ liệu |
| [docs.litellm.ai — Virtual Keys](https://docs.litellm.ai/docs/proxy/virtual_keys) | Yêu cầu database, `/key/generate`, hạn mức theo key |
| [docs.portainer.io](https://docs.portainer.io/) | Stack từ Git, GitOps updates, Access control |
| [learn.netdata.cloud](https://learn.netdata.cloud/) | Collector `go.d`, cú pháp file health, `health_alarm_notify.conf` |
| [docs.nvidia.com — Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) | Cài đặt và cấu hình runtime GPU |
| [trivy.dev](https://trivy.dev/) | Quét lỗ hổng image |
| [project-hami.io](https://project-hami.io/) | Chia và ép buộc hạn mức GPU trên Kubernetes, khi vượt quy mô của bài này |
| [docs.docker.com — Compose](https://docs.docker.com/reference/compose-file/) | Ngữ nghĩa chính xác của `deploy`, `ipc`, `depends_on` |

Các đường dẫn trên trỏ vào trang gốc của dự án thay vì trang con, vì cấu trúc tài liệu của các dự án này thay đổi khá thường xuyên.

---

## 18. Kết luận

Bộ ba vLLM, Portainer CE và Netdata cho bạn một cụm inference đủ nghiêm túc để chạy production ở quy mô một vài node, mà tổng chi phí vận hành chỉ là ba stack Docker.

Điểm mấu chốt không nằm ở việc chạy được model — việc đó chỉ mất mười phút. Nó nằm ở bốn thứ còn lại:

1. Cấu hình được version hoá trong Git, không ai sửa tay trên server.
2. Healthcheck phản ánh đúng trạng thái thật, và đã được kiểm chứng là chạy đúng chứ không phải khai cho có.
3. Metric ứng dụng được giám sát cùng chỗ với metric hạ tầng, nên khi chậm thì biết chậm ở đâu.
4. Bề mặt mạng được thu hẹp có chủ đích, và có một dòng lệnh để kiểm tra lại điều đó bất cứ lúc nào.

Có đủ bốn thứ đó thì bạn đang vận hành một hệ thống, chứ không phải trông một con server.

Khi nào nên rời khỏi kiến trúc này: khi cần tự động co giãn theo tải, khi số node vượt quá mức một người nắm hết được, hoặc khi nhiều đội cùng cần deploy độc lập lên chung hạ tầng. Ba dấu hiệu đó là lúc Kubernetes trả lại giá trị xứng với độ phức tạp nó mang theo — trước đó thì chưa.

Có một dấu hiệu thứ tư ít được nhắc: **nhiều đội cần dùng chung một GPU và cần được ép buộc hạn mức thật.** Cách chia bằng `--gpu-memory-utilization` ở mục 11.1 chỉ là thoả thuận giữa các container, không phải hàng rào. Khi cần hàng rào thật thì [HAMi](https://project-hami.io/) là lựa chọn đáng xem — dự án CNCF ở mức Incubating, chia GPU theo dung lượng nhớ và theo lõi trên Kubernetes, chạy được cả trên card phổ thông chứ không chỉ A100 và H100 như MIG.

Lưu ý khi đọc lời khuyên "lên K8s": HAMi giải bài toán **chia thiết bị**, không phải bài toán **phục vụ model**. Lên K8s thì vLLM vẫn ở nguyên đó, chỉ là được đóng gói lại và cần thêm một lớp điều phối như KServe hoặc Ray Serve. Đừng nghĩ K8s cộng HAMi là thay thế được toàn bộ những gì bài này làm.
