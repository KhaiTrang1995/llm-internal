# Ảo hoá LLM bằng vLLM, quản lý bằng Portainer CE và giám sát bằng Netdata

> Hướng dẫn triển khai một cụm inference LLM tự vận hành theo chuẩn MLOps: **vLLM** làm lớp phục vụ model, **LiteLLM** làm gateway, **Portainer CE** làm control plane cho container, **Netdata** làm lớp observability.

---

## 1. Tại sao là bộ ba này?

| Thành phần | Vai trò | Vì sao chọn |
|---|---|---|
| vLLM | Serving engine | PagedAttention + continuous batching cho throughput cao gấp nhiều lần so với chạy `transformers` thuần; expose sẵn API tương thích OpenAI nên mọi client có sẵn đều dùng được |
| LiteLLM | Model gateway | Một endpoint duy nhất cho nhiều model, quản lý API key, quota, fallback, logging |
| Portainer CE | Control plane | Deploy stack từ Git (GitOps), xem log/exec/health, giới hạn tài nguyên, phân quyền — không cần SSH vào server |
| Netdata | Observability | Agent per-node, độ phân giải 1 giây, tự phát hiện container Docker và GPU NVIDIA, có sẵn engine lưu trữ + alarm nên không cần dựng thêm Prometheus/Grafana |

Điểm quan trọng về Netdata trong bối cảnh này: nó có collector `go.d/prometheus`, mà vLLM lại expose metrics ở định dạng Prometheus tại `/metrics`. Nghĩa là Netdata vừa lấy được metrics hạ tầng (CPU, RAM, disk, cgroup của từng container, GPU qua `nvidia-smi`) vừa lấy được metrics ứng dụng (TTFT, KV cache usage, số request đang chờ) — trong cùng một agent.

---

## 2. Kiến trúc tổng thể

```mermaid
flowchart TB
    subgraph clients["Lớp ứng dụng"]
        A1["Open WebUI / chat app"]
        A2["RAG · agent service"]
    end

    subgraph gw["Lớp gateway"]
        G["LiteLLM proxy<br/>định tuyến · API key · quota"]
    end

    subgraph serve["Lớp serving — Docker host GPU"]
        V1["vLLM container A<br/>GPU 0 · cổng 8001"]
        V2["vLLM container B<br/>GPU 1 · cổng 8002"]
    end

    subgraph infra["Lớp hạ tầng"]
        M["Kho model<br/>HF cache volume · MinIO"]
        GPU["NVIDIA Container Toolkit"]
    end

    subgraph ops["Lớp vận hành"]
        P["Portainer CE<br/>stack · log · health"]
        N["Netdata agent<br/>cgroup · GPU · host"]
        C["go.d prometheus collector"]
    end

    A1 --> G
    A2 --> G
    G --> V1
    G --> V2
    V1 --> M
    V2 --> M
    V1 --> GPU
    V2 --> GPU

    P -.deploy / redeploy.-> serve
    N -.giám sát.-> serve
    C -.scrape /metrics.-> V1
    C -.scrape /metrics.-> V2
    C --> N
```

Bốn lớp tách bạch giúp bạn thay thế từng phần mà không đụng phần còn lại: đổi model chỉ chạm lớp serving, đổi chính sách quota chỉ chạm gateway, đổi cách cảnh báo chỉ chạm lớp vận hành.

> **Sơ đồ đầy đủ** — bản chi tiết hơn, có thêm vùng biên (DMZ), lớp hạ tầng và toàn bộ luồng vận hành: [`diagrams/architecture-llm-noi-bo.png`](diagrams/architecture-llm-noi-bo.png) · file nguồn draw.io: [`diagrams/architecture-llm-noi-bo.drawio`](diagrams/architecture-llm-noi-bo.drawio) · phần giải thích cách đọc: [README](README.md#kiến-trúc).

---

## 3. Chuẩn bị hạ tầng

Môi trường tham chiếu: Ubuntu 22.04/24.04, 1–2 GPU NVIDIA (Ampere trở lên), driver ≥ 550.

### 3.1 Cài driver và kiểm tra

```bash
nvidia-smi
```

### 3.2 Cài Docker Engine + Compose plugin

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
```

### 3.3 Cài NVIDIA Container Toolkit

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

Kiểm tra GPU đã "xuyên" được vào container:

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

Nếu lệnh này chưa ra bảng GPU thì đừng đi tiếp — mọi lỗi phía sau đều sẽ quy về đây.

### 3.4 Tạo network dùng chung

```bash
docker network create ai-net
```

Tất cả stack (vLLM, LiteLLM, Open WebUI) sẽ gắn vào network này để gọi nhau bằng tên service thay vì IP.

---

## 4. Cài Portainer CE

```yaml
# portainer-stack.yml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: always
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```

```bash
docker compose -f portainer-stack.yml up -d
```

Mở `https://<server-ip>:9443`, tạo tài khoản admin trong vài phút đầu (quá thời gian Portainer sẽ khoá vì lý do bảo mật, phải restart container để mở lại).

**Lưu ý bảo mật:** container này mount `docker.sock`, tức là ai vào được Portainer thì gần như có quyền root trên host. Đừng expose cổng 9443 ra Internet trần — hãy đặt sau reverse proxy có TLS và giới hạn IP, hoặc chỉ truy cập qua VPN.

---

## 5. Stack vLLM — trái tim của hệ thống

Tạo file `docker-compose.yml` cho stack `vllm`:

```yaml
services:
  vllm-qwen:
    image: vllm/vllm-openai:latest
    container_name: vllm-qwen
    restart: unless-stopped
    runtime: nvidia
    environment:
      - HUGGING_FACE_HUB_TOKEN=${HF_TOKEN}
      - VLLM_API_KEY=${VLLM_API_KEY}
      - NVIDIA_VISIBLE_DEVICES=0
    volumes:
      - hf-cache:/root/.cache/huggingface
    ports:
      - "8001:8000"
    ipc: host          # bắt buộc khi dùng tensor parallel
    shm_size: "16gb"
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
      start_period: 600s      # thời gian tải + warm-up model
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]
    networks: [ai-net]
    labels:
      - "mlops.role=inference"
      - "mlops.model=qwen2.5-7b"

volumes:
  hf-cache:
    external: true

networks:
  ai-net:
    external: true
```

### 5.1 Giải thích các tham số quan trọng

| Tham số | Ý nghĩa và cách chọn |
|---|---|
| `--gpu-memory-utilization` | Tỉ lệ VRAM vLLM được phép chiếm. 0.85–0.90 nếu GPU chỉ chạy một model; giảm xuống 0.45 khi chia GPU cho hai container |
| `--max-model-len` | Độ dài context tối đa. Đặt đúng nhu cầu thật — mỗi token tăng thêm đều ăn KV cache |
| `--max-num-seqs` | Số request chạy song song tối đa trong một batch. Cao thì throughput tốt nhưng TTFT xấu đi |
| `--enable-prefix-caching` | Cache lại phần prompt lặp lại. Rất đáng bật cho RAG và system prompt dài |
| `--tensor-parallel-size` | Số GPU dùng cho *một* model. Chỉ tăng khi model không vừa một GPU |
| `--served-model-name` | Tên model mà client nhìn thấy. Đặt tên ổn định để đổi model backend mà không phải sửa code client |
| `--quantization awq` / `fp8` | Dùng khi VRAM eo hẹp; đổi lại chất lượng giảm nhẹ và cần checkpoint tương ứng |
| `shm_size` + `ipc: host` | Bắt buộc khi tensor parallel > 1, nếu thiếu container sẽ crash lúc khởi tạo NCCL |

### 5.2 Vì sao `start_period` phải dài

Đây là chi tiết hay bị bỏ sót. Lần chạy đầu, vLLM phải tải hàng chục GB weight từ Hugging Face rồi mới build CUDA graph. Nếu `start_period` chỉ đặt 30s, Docker sẽ kết luận container không khoẻ và Portainer hiện trạng thái `unhealthy` màu cam — dù thực ra model đang tải bình thường. Đặt 600s cho lần đầu, sau khi weight đã nằm trong volume `hf-cache` thì thời gian khởi động chỉ còn 1–2 phút.

Ngược lại, nếu một container hiện `unhealthy` kéo dài quá `start_period`, đó là tín hiệu thật, cần xem log ngay.

---

## 6. Deploy stack bằng Portainer

### 6.1 Cách nhanh: Web editor

**Stacks → Add stack → Web editor**, dán nội dung compose ở trên. Kéo xuống mục **Environment variables**, khai báo `HF_TOKEN` và `VLLM_API_KEY`. Bấm **Deploy the stack**.

### 6.2 Cách chuẩn MLOps: Git repository

Đây là cách nên dùng cho môi trường thật, vì cấu hình hạ tầng được version hoá:

1. Đẩy `docker-compose.yml` lên Git repo (ví dụ `infra/vllm/docker-compose.yml`).
2. **Stacks → Add stack → Repository**, điền URL repo, branch và đường dẫn compose file.
3. Bật **GitOps updates**: chọn *Polling* (Portainer định kỳ kiểm tra commit mới) hoặc *Webhook* (repo bắn tín hiệu khi có commit).
4. Bật **Re-pull image** nếu muốn kéo image mới mỗi lần redeploy.

Kết quả: đổi model chỉ là một commit sửa `--model` và `--served-model-name`, review qua pull request, merge là hệ thống tự cập nhật. Không ai SSH vào server để sửa tay nữa — đó chính là ranh giới giữa "chạy được" và "vận hành được".

### 6.3 Những thứ nên làm ngay trong Portainer

- **Đặt tên stack theo môi trường**: `vllm-prod`, `vllm-staging` — Portainer nhóm container theo stack, nhìn danh sách sẽ gọn.
- **Dùng label** (`mlops.role`, `mlops.model`) để lọc nhanh trong Container list.
- **Bật Access control** nếu có nhiều người dùng: team dev chỉ được xem log, team platform mới được restart/remove.
- **Kiểm tra tab Stats** của container để xem GPU/RAM tức thời trước khi cần mở Netdata.

---

## 7. Chạy nhiều model song song

Có hai chiến lược, chọn theo lượng VRAM:

**Chiến lược A — mỗi model một GPU** (khuyến nghị): mỗi container gắn `device_ids: ["0"]`, `["1"]`… và `--gpu-memory-utilization 0.90`. Cách ly hoàn toàn, model này crash không ảnh hưởng model kia.

**Chiến lược B — hai model chung một GPU**: cả hai container cùng `device_ids: ["0"]`, mỗi container `--gpu-memory-utilization 0.45`. Tiết kiệm phần cứng nhưng KV cache của mỗi model bị thu nhỏ, throughput giảm rõ khi tải cao.

Thêm gateway để client chỉ cần biết một địa chỉ:

```yaml
  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    container_name: litellm
    restart: unless-stopped
    ports:
      - "4000:4000"
    volumes:
      - ./litellm-config.yaml:/app/config.yaml:ro
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    networks: [ai-net]
```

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
```

Gọi thử:

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5-7b","messages":[{"role":"user","content":"Xin chào"}]}'
```

---

## 8. Netdata — lớp giám sát

### 8.1 Triển khai agent

Deploy như một stack riêng trong Portainer:

```yaml
services:
  netdata:
    image: netdata/netdata:stable
    container_name: netdata
    hostname: gpu-node-01
    restart: unless-stopped
    pid: host
    network_mode: host
    runtime: nvidia                 # để Netdata thấy nvidia-smi
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=utility
    cap_add:
      - SYS_PTRACE
      - SYS_ADMIN
    security_opt:
      - apparmor:unconfined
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

Mở `http://<server-ip>:19999`. Ngay lập tức bạn có: CPU, RAM, disk I/O, network, và mục **Docker containers** với biểu đồ cgroup riêng cho từng container vLLM — không cần cấu hình gì thêm.

Mount `docker.sock` ở chế độ `ro` là để Netdata dịch container ID dài thành tên dễ đọc (`vllm-qwen` thay vì `a3f9c1...`).

### 8.2 Bật giám sát GPU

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

Chỉ số cần theo dõi: **GPU utilization**, **memory used**, **temperature**, **power draw**. Nhiệt độ chạm ngưỡng throttle là nguyên nhân số một khiến throughput tụt mà log vLLM không báo gì.

### 8.3 Scrape metrics của vLLM

Đây là bước biến Netdata từ "giám sát hạ tầng" thành "giám sát MLOps thật sự".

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

Restart Netdata rồi kiểm tra collector đã chạy:

```bash
docker restart netdata
docker exec -it netdata bash -c "cd /usr/libexec/netdata/plugins.d && ./go.d.plugin -d -m prometheus"
```

**Các metric của vLLM đáng quan tâm nhất:**

| Metric | Đọc như thế nào |
|---|---|
| `vllm:num_requests_running` | Số request đang sinh token. So với `--max-num-seqs` để biết đã bão hoà chưa |
| `vllm:num_requests_waiting` | Số request nằm chờ. Lớn hơn 0 kéo dài nghĩa là thiếu công suất — cần thêm replica hoặc GPU |
| `vllm:gpu_cache_usage_perc` | Tỉ lệ KV cache đã dùng. Chạm gần 1.0 thì request bắt đầu bị preempt, độ trễ tăng vọt |
| `vllm:time_to_first_token_seconds` | TTFT — chỉ số cảm nhận trực tiếp nhất của người dùng |
| `vllm:time_per_output_token_seconds` | Tốc độ sinh token, quyết định cảm giác "chữ chạy nhanh hay chậm" |
| `vllm:e2e_request_latency_seconds` | Độ trễ toàn trình, dùng cho SLO |
| `vllm:request_success_total` | Đếm request thành công; so với tổng request để suy ra tỉ lệ lỗi |

### 8.4 Đặt cảnh báo

```bash
docker exec -it netdata edit-config health.d/vllm.conf
```

```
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
     info: Số request đang chờ trong hàng đợi vLLM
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
     info: Mức sử dụng KV cache trên GPU
       to: sysadmin
```

Gửi cảnh báo ra Telegram/Discord/Slack qua `health_alarm_notify.conf`:

```bash
docker exec -it netdata edit-config health_alarm_notify.conf
```

Điền `SEND_TELEGRAM="YES"`, `TELEGRAM_BOT_TOKEN`, `DEFAULT_RECIPIENT_TELEGRAM` rồi `docker restart netdata`.

### 8.5 Vì sao không cần Prometheus + Grafana

Với quy mô một đến vài node GPU, Netdata đã bao trọn: thu thập, lưu trữ (dbengine nhiều tầng), dashboard tự sinh, và alarm engine. Bạn tiết kiệm được ba container và toàn bộ công sức viết dashboard. Chỉ nên cân nhắc bổ sung Prometheus khi cần lưu trữ dài hạn tập trung cho hàng chục node hoặc cần truy vấn PromQL phức tạp — và ngay cả khi đó, Netdata vẫn có thể xuất dữ liệu ra Prometheus qua exporting engine.

---

## 9. Vận hành hằng ngày

### 9.1 Đọc trạng thái trong Portainer

Cột **State** trong Container list là công cụ chẩn đoán nhanh nhất:

- `running` (xanh, không có chữ healthy) — container sống nhưng **chưa khai báo healthcheck**. Nên bổ sung, vì bạn không biết tiến trình bên trong có thực sự phục vụ được không.
- `healthy` — healthcheck đang trả về mã 0. Đây là trạng thái mục tiêu cho mọi container inference.
- `unhealthy` (cam) — healthcheck thất bại liên tiếp đủ số `retries`. Quy trình xử lý: xem log → thử gọi endpoint từ trong container → kiểm tra dependency.

```bash
docker inspect --format='{{json .State.Health}}' vllm-qwen | jq
docker logs --tail 200 vllm-qwen
```

### 9.2 Đổi model không gây gián đoạn

Vì `--served-model-name` tách rời khỏi `--model`, bạn có thể:

1. Deploy container mới (`vllm-qwen-v2`) với model mới, cùng `served-model-name` khác tạm thời.
2. Chờ healthcheck chuyển `healthy` và chạy vài request kiểm thử.
3. Sửa `api_base` trong LiteLLM trỏ sang container mới, reload gateway.
4. Gỡ container cũ.

Đây là blue-green deployment ở mức đơn giản nhất mà vẫn đúng nguyên tắc: không bao giờ có khoảng thời gian không có model nào phục vụ.

### 9.3 Backup những gì

| Đối tượng | Cách backup |
|---|---|
| Compose files | Nằm trong Git — đã xong |
| `portainer_data` | `docker run --rm -v portainer_data:/data -v $PWD:/backup alpine tar czf /backup/portainer.tgz /data` |
| `netdataconfig` + `netdatalib` | Tương tự — chứa cấu hình collector và lịch sử metrics |
| `hf-cache` | Không cần backup, tải lại được; nhưng nên giữ để tránh tải lại hàng chục GB |

---

## 10. Bảo mật

- **Không publish cổng vLLM ra ngoài.** Bỏ mục `ports` của container vLLM đi, chỉ để LiteLLM expose. Các container gọi nhau qua `ai-net` bằng tên service.
- **Luôn đặt `VLLM_API_KEY`.** Một endpoint vLLM mở là một GPU miễn phí cho người lạ.
- **Đặt Portainer và Netdata sau reverse proxy có TLS**, giới hạn theo IP hoặc VPN. Netdata mặc định không có xác thực ở bản agent tự host.
- **Dùng Docker secret hoặc file `.env` ngoài repo** cho `HF_TOKEN` và các key — đừng commit vào Git.
- **Giới hạn tài nguyên** bằng `mem_limit` và `cpus` để một container lỗi không kéo sập cả node.

---

## 11. Checklist trước khi coi là "chuẩn MLOps"

- [ ] Compose file nằm trong Git, deploy qua Portainer GitOps, không sửa tay trên server
- [ ] Mọi container inference đều có `healthcheck` với `start_period` đủ dài
- [ ] Model weight nằm trên volume riêng, không nằm trong lớp image
- [ ] `--served-model-name` ổn định, tách khỏi đường dẫn model thật
- [ ] Có gateway đứng trước, client không gọi thẳng vLLM
- [ ] Netdata thu được cả metrics hạ tầng, GPU và `vllm:*`
- [ ] Có alarm cho `num_requests_waiting` và `gpu_cache_usage_perc`, gửi ra kênh chat
- [ ] Không cổng nào của vLLM/Portainer/Netdata mở trực tiếp ra Internet
- [ ] Có quy trình đổi model theo kiểu blue-green
- [ ] Đã ghi lại baseline: TTFT và throughput ở mức tải bình thường, để so sánh khi có sự cố

---

## 12. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| Container `unhealthy` ngay sau khi deploy | `start_period` quá ngắn so với thời gian tải model | Tăng lên 600s, xem log để xác nhận đang tải weight |
| `CUDA out of memory` lúc khởi động | `gpu-memory-utilization` hoặc `max-model-len` quá lớn | Giảm `max-model-len` trước, sau đó mới giảm utilization |
| Crash khi `tensor-parallel-size > 1` | Thiếu `ipc: host` hoặc `shm_size` quá nhỏ | Thêm cả hai, `shm_size` tối thiểu 8–16 GB |
| Throughput tụt dần theo thời gian | GPU throttle vì nhiệt, hoặc KV cache đầy gây preempt | Xem chart nhiệt độ và `gpu_cache_usage_perc` trên Netdata |
| Netdata không thấy biểu đồ GPU | Container không có NVIDIA runtime | Thêm `runtime: nvidia` và biến `NVIDIA_VISIBLE_DEVICES` |
| Netdata không có chart `vllm:*` | Sai URL trong `go.d/prometheus.conf` hoặc vLLM có API key chặn `/metrics` | Kiểm tra bằng `curl` từ trong container Netdata |
| Tên container hiện dạng hash trong Netdata | Chưa mount `docker.sock` | Thêm mount `ro` và restart |

---

## Kết

Bộ ba vLLM + Portainer CE + Netdata cho bạn một cụm inference đủ nghiêm túc để chạy production ở quy mô một vài node, mà tổng chi phí vận hành chỉ là ba stack Docker. Điểm mấu chốt không nằm ở việc chạy được model — việc đó chỉ mất mười phút — mà ở ba thứ còn lại: cấu hình được version hoá trong Git, healthcheck phản ánh đúng trạng thái thật, và metrics ứng dụng được giám sát cùng chỗ với metrics hạ tầng. Có đủ ba thứ đó thì bạn đang vận hành một hệ thống, chứ không phải trông một con server.
