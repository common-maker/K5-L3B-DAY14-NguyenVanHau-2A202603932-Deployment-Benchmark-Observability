# Day 14 Lab — Mission Answers

---

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns phát hiện trong `01-localhost-vs-production/develop/app.py`

1. **Hardcode secrets trong mã nguồn (dòng 17–18):** `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"` và `DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"`. Khi push lên Git, secret bị lộ vĩnh viễn trong lịch sử commit.
2. **Hardcode cấu hình / không tách config theo môi trường (dòng 21–22):** `DEBUG = True` và `MAX_TOKENS = 500` viết cứng trong code thay vì đọc từ biến môi trường (vi phạm nguyên lý 12-Factor).
3. **Dùng `print()` thay vì structured logging và làm lộ secret ra log (dòng 33–38):** `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` vừa khó parse/tìm kiếm trên hệ thống log tập trung (Loki, Datadog) vừa ghi thẳng API key ra stdout.
4. **Thiếu health check và readiness endpoint (`/health`, `/ready`):** Cloud platform và load balancer không biết container còn sống hay đã sẵn sàng nhận traffic để tự động restart hoặc ngắt route.
5. **Bind cứng `host="localhost"`, `port=8000` và bật `reload=True` (dòng 51–53):** Trong container hoặc cloud (Railway/Render/Cloud Run), app phải bind `0.0.0.0`, đọc `PORT` từ biến môi trường, và tắt auto-reload ở production.
6. **Không có cơ chế graceful shutdown:** Khi container nhận `SIGTERM`, process dừng đột ngột, dễ cắt ngang các request đang xử lý (in-flight).

### Exercise 1.2: Kết quả gọi bản develop (`01-localhost-vs-production/develop/app.py`)

```http
POST /ask?question=Hello HTTP/1.1
HTTP/1.1 200 OK
content-type: application/json

{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

Trên stdout của bản develop cũng in trực tiếp `[DEBUG] Using key: sk-hardcoded-fake-key-never-do-this` — minh họa rõ rủi ro lộ secret qua log.

### Exercise 1.3: So sánh Develop vs Production (`01-localhost-vs-production/production/app.py`)

| Feature | Develop (`develop/app.py`) | Production (`production/app.py`) | Tại sao quan trọng? |
| --- | --- | --- | --- |
| **Config & Secrets** | Hardcode `OPENAI_API_KEY`, `DATABASE_URL`, `port=8000` (dòng 17–18, 52) | Đọc qua `config.py` từ env vars + fail-fast `validate()` khi thiếu `AGENT_API_KEY` ở production (dòng 24, 196–198) | Cùng một image chạy được ở dev/staging/prod, tránh lộ secret trong Git và phát hiện thiếu cấu hình ngay lúc khởi động. |
| **Health / Readiness** | Không có | Có `GET /health` (liveness, dòng 135–149) và `GET /ready` (readiness trả 503 khi chưa ready, dòng 152–161) | Orchestrator tự restart container khi chết (`/health`) và load balancer chỉ gửi traffic khi app sẵn sàng (`/ready`). |
| **Logging** | `print("[DEBUG] ...")`, in cả API key (dòng 33–38) | Structured JSON logging qua `logging` + `json.dumps` (dòng 28–32, 111–122), không log secret | Dễ thu thập, lọc, truy vấn và gắn alert trong Datadog/Loki/Cloud Logging; bảo vệ dữ liệu nhạy cảm. |
| **Shutdown** | Thoát đột ngột | Dùng FastAPI `lifespan` (dòng 39–67) và bắt `SIGTERM` (dòng 180–189) | Cho phép request đang chạy hoàn thành trước khi đóng kết nối và thoát, tránh lỗi 502/mất request khi rolling deploy. |
| **Network & Runtime** | `host="localhost"`, `reload=True` (dòng 51, 53) | `host="0.0.0.0"`, `port=settings.port`, `reload=settings.debug`, có CORS middleware (dòng 77–82, 194–198) | Container nhận được traffic từ bên ngoài, tuân theo `PORT` của cloud platform và không lãng phí tài nguyên cho file watcher. |

Kết quả test bản production (`GET /health` và `POST /ask`):
```http
HTTP/1.1 200 OK
{"status":"ok","uptime_seconds":0.7,"version":"1.0.0","environment":"production","timestamp":"2026-11-26T10:10:03.843985+00:00"}

HTTP/1.1 200 OK
{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","model":"gpt-4o-mini"}
```

---

## Part 2: Docker Containerization

### Exercise 2.1: Trả lời 4 câu hỏi về `02-docker/develop/Dockerfile`

1. **Base image là gì?** `python:3.11` (bản đầy đủ chứa nhiều công cụ hệ thống và build tools, dung lượng lớn).
2. **Working directory là gì?** `/app` (`WORKDIR /app`).
3. **Tại sao `COPY requirements.txt` đứng trước `COPY app.py`?** Để tận dụng **Docker layer cache**: khi chỉ sửa source code (`app.py`) mà không đổi `requirements.txt`, Docker tái sử dụng layer `pip install`, giảm thời gian rebuild rất nhiều.
4. **`CMD` vs `ENTRYPOINT` khác nhau thế nào?**
   - `ENTRYPOINT` định nghĩa lệnh chính cố định của container (khó bị ghi đè trừ khi truyền `--entrypoint`).
   - `CMD` cung cấp lệnh mặc định hoặc tham số mặc định cho `ENTRYPOINT`, và dễ dàng bị ghi đè khi truyền đối số ở cuối lệnh `docker run`.

### Exercise 2.2: Kết quả chạy container `my-agent:develop`

Build từ gốc repo (`docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .`), chạy container và gọi `POST /ask?question=What%20is%20Docker?`:
```http
HTTP/1.1 200 OK
content-type: application/json

{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
```

### Exercise 2.3: So sánh kích thước image (đo thực tế bằng `docker images` / `docker inspect`)

- **Develop (`my-agent:develop`):** `1.67 GB` (`1,667,787,646` bytes ≈ `1,667.8 MB`)
- **Production (`my-agent:advanced`):** `240 MB` (`239,815,407` bytes ≈ `239.8 MB`)
- **Chênh lệch:** giảm **`85.6%`** dung lượng (nhỏ hơn `1,428.0 MB`).

**Lý do image production nhỏ hơn:**
- **Stage 1 (`builder`):** dùng `python:3.11-slim`, cài `gcc`, `libpq-dev` và `pip install --no-cache-dir --user -r requirements.txt` vào `/root/.local`.
- **Stage 2 (`runtime`):** bắt đầu lại từ `python:3.11-slim` sạch, chỉ `COPY --from=builder /root/.local /home/appuser/.local`, không mang theo `gcc`, header files hay build cache, đồng thời chạy bằng user non-root `appuser`.

### Exercise 2.4: Kiến trúc Docker Compose stack (`02-docker/production/docker-compose.yml`) và kết quả test

```text
Client (:80)
   │
   ▼
[ nginx (nginx:alpine) ] ──(internal network)──▶ [ agent (FastAPI :8000, non-root) ]
                                                        │                │
                                                        ▼                ▼
                                            [ redis:7-alpine ]   [ qdrant:v1.9.0 ]
                                             (volume redis_data)  (volume qdrant_data)
```

- Các service chạy cùng mạng bridge `internal`; chỉ `nginx` mở cổng `80/443` ra host. `agent` có `depends_on` với `condition: service_healthy` cho cả `redis` và `qdrant`.
- Kết quả test qua Nginx (`http://localhost/health` và `http://localhost/ask`):
```http
HTTP/1.1 200 OK
Server: nginx
{"status":"ok","uptime_seconds":6.2,"version":"2.0.0","timestamp":"2026-11-26T10:47:29.970956"}

HTTP/1.1 200 OK
Server: nginx
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

---

## Part 3: Cloud Deployment

### Exercise 3.2: Deploy agent Part 6 (`06-lab-complete/`) lên Render

- **Public URL:** https://day14-production-agent-1qhn.onrender.com
- **Nền tảng:** Render (Blueprint `render.yaml` gồm Docker Web Service `day14-production-agent` + managed Key Value / Redis `day14-agent-redis`).
- **Kết quả kiểm tra live:** `/health` → `200`, `/ready` → `200` (Redis kết nối thành công), `POST /ask` không có key → `401`, `POST /ask` có `X-API-Key` → `200`.
- **Chi tiết test & ảnh chụp:** xem [DEPLOYMENT.md](DEPLOYMENT.md) và thư mục `screenshots/` (`dashboard.png`, `running.png`, `test.png`).

### So sánh `railway.toml` vs `render.yaml`

| Tiêu chí | `railway.toml` (Railway) | `render.yaml` (Render Blueprint) |
| --- | --- | --- |
| **Định dạng & phạm vi** | TOML, cấu hình build/deploy cho **1 service** hiện tại (`[build]`, `[deploy]`). | YAML (Infrastructure-as-Code), khai báo được **nhiều service + Redis/DB + envVars** trong cùng 1 file. |
| **Khai báo Docker & Healthcheck** | `builder = "DOCKERFILE"`, `healthcheckPath = "/health"`. | `type: web`, `runtime: docker`, `healthCheckPath: /health`. |
| **Quản lý biến môi trường & secret** | Đặt trên Railway Dashboard hoặc qua `railway variables set` (không khai báo trực tiếp trong `railway.toml`). | Khai báo trực tiếp mục `envVars` trong `render.yaml`; secret dùng `generateValue: true` hoặc `sync: false` để không lộ giá trị trong Git. |
| **Khi nào chọn** | Triển khai nhanh từ CLI (`railway up`), thử nghiệm prototype nhanh với managed Redis 1-click. | Quản lý toàn bộ kiến trúc multi-service theo kiểu GitOps/Blueprint tự đồng bộ từ GitHub repo. |

### Exercise 3.3: Phân tích CI/CD pipeline Cloud Run (`03-cloud-deployment/production-cloud-run/`)

Pipeline trong `cloudbuild.yaml` gồm 4 bước chạy tuần tự khi push lên `main`: (1) chạy unit test bằng `pytest` trong container `python:3.11-slim`, (2) build Docker image gắn tag `$COMMIT_SHA` và `latest` tận dụng `--cache-from`, (3) push toàn bộ tag lên Google Container Registry (`gcr.io/$PROJECT_ID/ai-agent`), và (4) triển khai lên Cloud Run vùng `asia-southeast1` với `min-instances=1`, `max-instances=10`, giới hạn `512Mi` RAM / `1` CPU và nạp `OPENAI_API_KEY` từ Secret Manager. File `service.yaml` mô tả cấu hình dịch vụ dạng Knative IaC tương ứng (concurrency 80, `livenessProbe` tại `/health`, `startupProbe` tại `/ready`, và tham chiếu secret qua `secretKeyRef`).

---

## Part 4: API Security

### Exercise 4.1: API Key Authentication (`04-api-gateway/develop/app.py`)

- **Không có `X-API-Key` → HTTP 401:**
```http
HTTP/1.1 401 Unauthorized
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}
```
- **Có `X-API-Key: secret-key-123` → HTTP 200:**
```http
HTTP/1.1 200 OK
content-type: application/json

{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

### Exercise 4.2 & 4.3: JWT Authentication & Rate Limiting (`04-api-gateway/production/app.py`)

- Thuật toán trong `rate_limiter.py`: **Sliding Window Counter** (dùng `deque` lưu timestamp của các request trong cửa sổ `60` giây; giới hạn `10` req/phút cho `student`, `100` req/phút cho `admin`).
- Lấy JWT từ `POST /auth/token` với tài khoản `student` / `demo123` (token đã được che `Bearer <REDACTED_JWT>`).
- **Request 1 với JWT → HTTP 200:**
```http
HTTP/1.1 200 OK
content-type: application/json
x-content-type-options: nosniff
x-frame-options: DENY

{"question":"Explain JWT","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":9,"budget_remaining_usd":1.6e-05}}
```
- **Gọi liên tục đến request thứ 11 → HTTP 429 Too Many Requests:**
```http
HTTP/1.1 429 Too Many Requests
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
x-ratelimit-reset: 1795689707
retry-after: 59
content-type: application/json

{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

### Exercise 4.4: Cách thiết kế Cost Guard với Redis

Rate limit chỉ bảo vệ **tốc độ gọi (RPS/RPM)** chứ không chặn được chi phí tăng đột biến khi mỗi prompt rất dài hoặc dùng model đắt tiền — vì vậy cần cả **Cost Guard** để bảo vệ ngân sách. Cách cài đặt production:
- Lưu tổng chi phí theo kỳ (ngày hoặc tháng) trong Redis với key `cost:daily:{YYYY-MM-DD}` (hoặc `budget:{user_id}:{YYYY-MM}`).
- **Trước khi gọi LLM (`check_budget`):** đọc giá trị hiện tại từ Redis; nếu `current >= budget` trả về **HTTP 402 Payment Required**.
- **Sau khi gọi LLM (`record_cost`):** tính chi phí dựa trên `input_tokens * PRICE_INPUT + output_tokens * PRICE_OUTPUT`, cộng dồn bằng lệnh atomic `INCRBYFLOAT` và đặt `EXPIRE` tự động dọn key sau khi hết chu kỳ.

---

## Part 5: Scaling & Reliability

### Exercise 5.1–5.3: Health Checks, Graceful Shutdown & Stateless Design

- **Liveness (`/health`) vs Readiness (`/ready`):**
  - `/health` kiểm tra process còn sống (luôn trả `200` khi process chạy bình thường, kể cả khi dependency như Redis tạm gián đoạn — tránh vòng lặp restart vô ích).
  - `/ready` kiểm tra khả năng nhận traffic thật (ping Redis/DB; trả `503` khi mất kết nối hoặc đang shutdown để load balancer tạm ngừng điều hướng traffic vào instance đó).
- **Graceful Shutdown:** khi nhận `SIGTERM`, app ngừng nhận request mới, chờ các request in-flight hoàn thành, đóng kết nối Redis/DB rồi thoát với exit code `0`.
- **Stateless Design:** không lưu conversation history, rate limit counter hay budget trong RAM của process; lưu tập trung ở Redis để mọi instance đều đọc/ghi chung một trạng thái khi scale ngang.

### Exercise 5.4 & 5.5: Kết quả chạy Load Balancing 3 instances + `test_stateless.py`

Chạy trong `05-scaling-reliability/production/` với lệnh `docker compose -p k5-day14-scaling up -d --build --scale agent=3` rồi chạy `python test_stateless.py` (qua Nginx cổng `8080`, endpoint `POST /chat`):

```text
============================================================
Stateless Scaling Demo
============================================================

Session ID: 8048865a-a2df-4226-899b-6c0f4b6afd1f

Request 1: [instance-b178be]
  Q: What is Docker?
Request 2: [instance-e8372c]
  Q: Why do we need containers?
Request 3: [instance-e9b3f2]
  Q: What is Kubernetes?
Request 4: [instance-b178be]
  Q: How does load balancing work?
Request 5: [instance-e8372c]
  Q: What is Redis used for?

------------------------------------------------------------
Total requests: 5
Instances used: {'instance-e8372c', 'instance-b178be', 'instance-e9b3f2'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

**Giải thích:** Nginx phân phối 5 request vòng tròn (round-robin) tới cả 3 instance khác nhau (`instance-b178be`, `instance-e8372c`, `instance-e9b3f2`), nhưng toàn bộ 10 tin nhắn (5 câu hỏi + 5 câu trả lời) của phiên `8048865a-a2df-4226-899b-6c0f4b6afd1f` vẫn còn nguyên vẹn vì lịch sử được lưu tập trung trong Redis.

---

## Part 6: Final Project — Kết quả `check_production_ready.py`

Chạy đầy đủ (có Docker và môi trường POSIX Linux) trong `06-lab-complete/`:

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 43/43 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

---

## AI Log

- **Công cụ sử dụng:** Antigravity (AI coding assistant).
- **Nội dung đã hỏi / hỗ trợ:**
  1. Thiết kế kiến trúc và hoàn thiện các module TODO trong `06-lab-complete/` (`config.py`, `redis_client.py`, `auth.py`, `rate_limiter.py`, `cost_guard.py`, `main.py`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`, `render.yaml`).
  2. Chạy `check_production_ready.py` trong container POSIX Linux (`python:3.11-slim` mount Docker socket) trên Windows để kiểm tra đầy đủ cả SIGTERM graceful shutdown và Docker build (`297 MB`), đạt `PASS 12/12 (43/43 checks)`.
  3. Hỗ trợ chạy các bài thực hành Part 1–5 và Part 7 (load test, eval, sửa `KNOWLEDGE_BASE` cho `security-02` và `scaling-03`, chạy stack observability Docker Compose, thu thập metrics/traces/alerts) và tổng hợp báo cáo từ số liệu đo thực tế.
- **Tự kiểm tra & xác minh:** Đã chạy trực tiếp từng lệnh kiểm thử trên máy (Docker builds, `curl -i`, `test_stateless.py`, `check_production_ready.py`, `load_test.py`, `run_eval.py`, `promtool`, Locust headless), đối chiếu toàn bộ số liệu với file JSON/CSV đầu ra và kiểm tra không có secret/`.env` bị commit.
