# Benchmark & Observability Report — Day 14

> Mọi con số trong báo cáo này được đo trực tiếp từ `reports/*.json`, `benchmark-results/*.csv` và ảnh chụp trong `screenshots/`.

**Họ tên:** Nguyen Van Hau (`2A202603932`)  
**Ngày chạy:** 2026-11-26  
**Môi trường:** Windows 11 (ThinkPad T14 G4), Python 3.11.9, Docker Desktop 29.9.3 / Compose v5.7.0

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
| --- | --- | --- |
| p95 latency `/ask` | `< 500 ms` (develop) / `< 1000 ms` (production alert) | Đảm bảo 95% người dùng nhận phản hồi dưới 0.5–1 giây cho trải nghiệm hội thoại mượt mà, đồng thời bám sát ngưỡng cảnh báo `AgentHighLatencyP95` (> 1s) và `load_test.py` (500 ms). |
| Error rate `/ask` | `< 2.0 %` (develop) / `< 5.0 %` (production alert) | Cho phép sai số nhỏ từ lỗi upstream thoáng qua (~1% mặc định), nhưng phát hiện ngay suy giảm độ tin cậy (alert `AgentHighErrorRate` kích hoạt khi > 5%). |
| Accuracy trên golden dataset | `≥ 85 %` (CI gate) / `100 %` (sau khi vá KB) | Đảm bảo agent v2 trả lời đúng các chủ đề cốt lõi và không có regression khi cập nhật prompt/KB trước khi merge PR. |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2, 300 requests/mức)

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO (p95 ≤ 500ms, err ≤ 2%) |
| ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1 | 3.41 | 227.0 | 319.2 | 1742.9 | 0.67% | PASS |
| 10 | 35.70 | 215.9 | 330.1 | 1708.8 | 0.67% | PASS |
| 50 | 13.59 | 2210.5 | 10161.9 | 14159.4 | 1.00% | FAIL (p95 > 500ms) |
| 100 | 16.67 | 4734.9 | 13621.9 | 16858.1 | 1.33% | FAIL (p95 > 500ms) |

*Nguồn số liệu: `reports/load_v2_c1.json`, `reports/load_v2_c10.json`, `reports/load_v2_c50.json`, `reports/load_v2_c100.json`.*

**Nhận xét:** RPS **không** tăng tuyến tính theo concurrency. Từ `c=1` lên `c=10`, RPS tăng mạnh gần 10.5× (`3.41` → `35.70 req/s`) trong khi p50 và p95 gần như không đổi (`~216–330 ms`) vì event loop của 1 process `uvicorn` xử lý tốt I/O async song song ở mức tải vừa. Tuy nhiên từ `c=50` và `c=100`, 1 process đơn lẻ trên localhost bị bão hòa (saturation / queueing delay + overhead JSON logging & socket contention trên Windows), khiến RPS giảm xuống `13.59–16.67 req/s` và p95 vọt lên `10.16–13.62 s` (vi phạm nặng SLO 500 ms).

### 2.2 Tail latency (`concurrency=20`, `requests=300`)

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
| --- | ---: | ---: | ---: |
| `0` | 203.9 | 245.7 | 292.5 |
| `0.03` (mặc định) | 278.7 | 373.1 | 1728.3 |
| `0.1` | 345.8 | 1710.0 | 1758.5 |

*Nguồn số liệu: `reports/load_v2_slow_0.json`, `reports/load_v2_slow_0.03.json`, `reports/load_v2_slow_0.1.json`.*

**Nhận xét:** **p99** (và **p95** khi tỉ lệ chậm đạt 10%) nhạy nhất với request chậm. Khi `MOCK_SLOW_RATE` tăng từ `0` lên `0.03`, latency trung bình (`avg`) chỉ tăng nhẹ `+74.8 ms` (`203.9` → `278.7 ms`), nhưng **p99 nhảy vọt gần 6×** (`292.5` → `1728.3 ms`); lên `0.1` thì **p95 cũng tăng ~7×** (`245.7` → `1710.0 ms`). Vì `average` bị làm mượt bởi 90–97% request nhanh và che giấu hoàn toàn trải nghiệm tệ của nhóm người dùng gặp tail latency, SLO bắt buộc phải đặt theo **p95 hoặc p99**.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 (`eval_v1.json`) | Agent v2 (`eval_v2.json`) | Agent v2 sau khi sửa KB (`eval_v2_fixed.json`) |
| --- | ---: | ---: | ---: |
| Accuracy | 4.35% (1/23) | 91.30% (21/23) | **100.0% (23/23)** |
| Avg tokens / câu | 57.3 | 109.0 | 113.8 |
| Tổng cost (USD) | $0.000408 | $0.000760 | $0.000792 |
| Cost / câu đúng (USD) | $0.00040755 | $0.00003619 | **$0.00003443** |
| Latency p50 / p95 (ms) | 171.4 / 200.8 | 215.5 / 1555.0 | 218.8 / 417.4 |
| Quality gate | FAIL (< 80%) | PASS (≥ 80%, 0 regression) | **PASS (≥ 100%, 0 regression)** |

**Những câu v2 trả lời sai ban đầu và cách sửa (trong `utils/mock_llm.py`, không sửa `golden_dataset.jsonl`):**

| ID | Keyword bị thiếu | Cách sửa |
| --- | --- | --- |
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry `(["jwt"], ...)` vào `KNOWLEDGE_BASE` giải thích sự khác biệt giữa API key và JWT (token có chữ ký số, chứa thông tin user và thời điểm hết hạn). |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry `(["hpa", "kubernetes", "autoscal"], ...)` vào `KNOWLEDGE_BASE` mô tả Kubernetes HPA tự động scale pod dựa trên CPU, memory hoặc custom metrics. |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
- Agent v2 tốn nhiều token hơn (~1.9–2.0× so với v1) và thêm ~20–45 ms latency cho bước retrieval (`search_knowledge_base`), nên tổng chi phí tăng gần gấp đôi (`$0.000408` → `$0.000792`).
- Tuy nhiên, nếu đo theo **cost / câu đúng**, v2 (sau khi sửa KB) **rẻ hơn gần 12×** so với v1 (`$0.00003443` vs `$0.00040755`), vì v1 gần như chỉ trả lời chung chung (1/23 đúng). Do đó, "cost / câu đúng" phản ánh giá trị thực tốt hơn nhiều so với "cost / câu".
- **Quality gate trong CI:** Đã tạo workflow [.github/workflows/eval.yml](.github/workflows/eval.yml) chạy `python eval/run_eval.py --url http://127.0.0.1:8002 --min-accuracy 0.85` trên mỗi Pull Request. Khi accuracy dưới ngưỡng hoặc có câu bị regression so với baseline, `run_eval.py` thoát với **exit code 1**, làm GitHub Actions job fail và chặn merge tự động.

**Trả lời Exercise 7.1 (Metrics & Cardinality):**
- Ví dụ 3 loại metric trong `/metrics`: Counter (`http_requests_total`), Gauge (`agent_in_flight_requests`), Histogram (`http_request_duration_seconds`, và metric mới thêm `agent_question_length_chars`).
- Nếu dùng URL thật (`request.url.path`) thay cho route template (`route.path` / `unmatched`), bot quét hàng nghìn đường dẫn ngẫu nhiên (`/wp-admin`, `/.env`, `/a1b2c3`...) sẽ tạo ra hàng nghìn time series mới (**high cardinality explosion**), làm Prometheus tốn RAM nghiêm trọng và chậm truy vấn.

---

## 4. Observability stack (production)

### 4.1 Screenshot & Exercise 7.4

- [x] Dashboard Grafana khi có tải: [screenshots/grafana-dashboard.png](screenshots/grafana-dashboard.png)
- [x] Trace chậm trong Jaeger: [screenshots/jaeger-slow-trace.png](screenshots/jaeger-slow-trace.png)
- [x] Trace lỗi trong Jaeger: [screenshots/jaeger-error-trace.png](screenshots/jaeger-error-trace.png)
- [x] Trang Alerts của Prometheus với 3 alert đang **FIRING**: [screenshots/prometheus-alert-firing.png](screenshots/prometheus-alert-firing.png)

**Trả lời câu hỏi Exercise 7.4 (quan sát từ Grafana & stack):**
1. **p95 và avg:** Trong lúc chạy tải bình thường (`MOCK_SLOW_RATE=0.03`), avg ở mức ~240 ms, p95 ~250–270 ms, còn p99 vọt lên ~1.7–1.8 s. Khoảng cách lớn giữa p99 và avg cho thấy có một nhóm nhỏ request (~3%) bị tail latency kéo dài ~1.5 s.
2. **Requests/s theo instance:** Nginx chia traffic **rất đều** cho 2 instance (`172.19.0.5:8000` và `172.19.0.9:8000` cùng đạt ~30 req/s mỗi instance, tổng ~60 req/s) nhờ cơ chế round-robin.
3. **Vì sao input tokens/s lớn hơn output tokens/s?** Vì agent v2 (RAG) ghép `SYSTEM_PROMPT` + ngữ cảnh truy xuất từ `KNOWLEDGE_BASE` + câu hỏi của người dùng vào prompt đầu vào (~72–95 input tokens), trong khi câu trả lời đầu ra ngắn gọn hơn (~35–55 output tokens).
4. **`curl -i http://localhost:8080/metrics` trả về gì? Vì sao?** Trả về **`HTTP/1.1 404 Not Found`** từ Nginx (`nginx/1.28.3`). Lý do bảo mật: `nginx.conf` chủ động chặn truy cập `/metrics` từ bên ngoài để không lộ thông tin nội bộ; chỉ Prometheus trong mạng nội bộ Docker (`obs_net`) mới được phép scrape trực tiếp `agent:8000/metrics`.

### 4.2 Thí nghiệm "phá hệ thống" (Chaos & Alerts)

Unit test alert rules bằng `promtool test rules /p/alert_rules_test.yml` đạt **`SUCCESS`**.  
Kết quả chạy thí nghiệm trực tiếp trên stack (bật đồng thời A, B, C với 15 luồng tải liên tục, và D `docker pause` instance `agent-2` ở t=103.8s):

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
| --- | --- | --- | --- | --- |
| A | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` (`for: 1m`) | **83.8 s** | `Error rate` & `Requests/s theo status code` (cột 503 tăng ~20%) |
| B | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` (`for: 2m`) | **144.0 s** | `Latency /ask — p50 / p95 / p99` (đường p95 vượt ngưỡng 1s) |
| C | `LLM_MODEL=mock-llm-large` | `LLMCostBurnRateHigh` (`for: 2m`) | Vào trạng thái `pending` sau **33.7 s** (cần đủ `for: 2m` → firing ~154 s) | `Cost burn rate (USD/giờ)` (vượt ngưỡng $2/giờ) & `LLM latency p95 theo model` |
| D | `docker pause` 1 instance (`agent-2`) | `AgentInstanceDown` (`for: 30s`) | **40.1 s** | `Instances` (giảm từ 2 → 1) & `Requests/s theo instance` |
| E | `AGENT_VERSION=v1` | **Không có alert nào firing** | N/A | `Retrieval hit ratio (agent v2)` giảm về `0%`, `Tokens/s` giảm, nhưng latency/error đều xanh |

**Thí nghiệm E không làm alert nào firing. Làm sao phát hiện loại sự cố này trong production?**
Các alert hạ tầng (4 Golden Signals: traffic, latency, errors, saturation) chỉ đo *hệ thống có chạy nhanh và không trả 5xx hay không*, chứ không biết *câu trả lời có đúng hay không*. Để phát hiện suy giảm chất lượng (silent regression) trong production cần kết hợp:
1. **CI/CD Eval Quality Gate:** chạy `eval/run_eval.py` trên golden dataset trước mỗi lần deploy (chặn merge nếu accuracy giảm hoặc có regression).
2. **Online / Canary Evaluation:** chạy LLM-as-a-judge định kỳ trên một tỉ lệ sample traffic thật (vd 1–5%) và xuất metric `agent_eval_accuracy` sang Prometheus để đặt alert.
3. **Domain/RAG Metrics & User Feedback:** giám sát `retrieval_hit_ratio` (đặt alert khi tụt đột ngột về 0%), độ dài câu trả lời bất thường và tỉ lệ thumbs-down / retry của người dùng.

### 4.3 Debug bằng trace

Trace chậm nhất tìm được trong Jaeger (`screenshots/jaeger-slow-trace.png`):

- `trace_id`: `121a355a3e9a2fa9059a7ffc5ec02c8d`
- Tổng thời gian (`POST /ask`): **`1718.35 ms`** (`agent.run`: `1715.36 ms`)
- Span chiếm nhiều thời gian nhất: **`chat mock-llm-small`** (**`1699.58 ms`**, chiếm **`98.9%`** tổng thời gian; trong khi `agent.retrieve_context` chỉ mất `15.50 ms` = `0.9%`)
- Dòng log JSON tương ứng (grep theo `trace_id` từ `docker compose -p k5-day14-observability logs agent`):

```json
{"ts": "2026-11-26T10:55:40.891475+00:00", "level": "INFO", "service": "observable-agent", "instance": "5344793392fd", "event": "llm_call", "trace_id": "121a355a3e9a2fa9059a7ffc5ec02c8d", "span_id": "b2319c1eb9a8ff81", "request_id": "51130eebc6a8", "model": "mock-llm-small", "agent_version": "v2", "input_tokens": 95, "output_tokens": 55, "cost_usd": 4.7e-05, "llm_ms": 1698.6}
```

*(Trace lỗi tham khảo trong `screenshots/jaeger-error-trace.png`: `trace_id = a8a6d59cfa4a25401430c87c1641b57a`, tổng thời gian `90.4 ms`, trả HTTP `503` do `Upstream LLM error: 503 Service Unavailable (mock)`.)*

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

Số liệu `POST /ask` trích trực tiếp từ `benchmark-results/scale_1_stats.csv` và `benchmark-results/scale_3_stats.csv`:

| Số instance | RPS (`/ask`) | RPS (Aggregated) | p50 (ms) | p95 (ms) | p99 (ms) | Failures (`/ask`) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 59.25 | 65.79 | 200 | 270 | 1700 | 61 / 7036 (0.87%) |
| 3 | 59.60 | 65.58 | 200 | 250 | 1700 | 67 / 7082 (0.95%) |

**Giải thích kết quả:**
- Khi tăng từ 1 lên 3 instance, **p95 của `/ask` giảm nhẹ từ `270 ms` xuống `250 ms`** (và p95 của `/health` giảm rõ rệt từ `26 ms` xuống `17 ms`, p99 từ `250 ms` xuống `67 ms` nhờ giảm tranh chấp CPU trên mỗi container `0.5 vCPU`).
- Tuy nhiên, **RPS tổng gần như không tăng (`59.25` → `59.60 req/s`) và p99 vẫn giữ ở `1700 ms`**. Nút thắt không nằm ở số lượng instance agent mà nằm ở hai chỗ:
  1. **Tải đầu vào bị giới hạn bởi `wait_time` của Locust:** 100 user ảo với thời gian nghỉ cố định (`between(0.5, 2.0)` s) chỉ phát sinh tối đa ~60–66 req/s dù backend có dư công suất.
  2. **Độ trễ cố hữu của upstream LLM (I/O-bound):** Mỗi lời gọi LLM tốn ~150–200 ms và 3% request chậm thêm 1500 ms (`MOCK_SLOW_RATE=0.03`), nên scale ngang số container không thể giảm p99 của chính upstream LLM — muốn cải thiện p99 phải dùng timeout + retry/hedging, semantic caching hoặc đổi model nhanh hơn.

---

## 6. Kết luận

- **3 điều quan trọng rút ra về benchmark & observability:**
  1. **Đặt SLO theo percentile (p95/p99), không theo average:** chỉ 3% request chậm đã làm p99 tăng gần 6× trong khi avg chỉ nhích nhẹ.
  2. **Đo cả hiệu năng lẫn chất lượng (eval quality gate):** hệ thống xanh toàn bộ 4 Golden Signals vẫn có thể trả lời sai hoàn toàn (như thí nghiệm `AGENT_VERSION=v1`), nên bắt buộc phải có golden dataset + CI gate.
  3. **Liên kết 3 trụ cột Metrics – Traces – Logs:** Metrics phát hiện bất thường nhanh (alerts), Trace chỉ ra đúng span gây chậm (`chat mock-llm-small` chiếm 98.9%), và `trace_id` trong JSON log nối thẳng tới bối cảnh chi tiết của request.
- **Nếu đưa agent này lên production thật, cần bổ sung thêm:**
  - **Metrics & Alerts cho chất lượng và bảo mật:** `agent_eval_accuracy` (online eval sample), `agent_rate_limited_total` (tỉ lệ HTTP 429 phát hiện tấn công/abuse), `agent_budget_rejected_total` (HTTP 402), và `redis_latency_seconds`.
  - **Alerting & Routing:** tích hợp Prometheus Alertmanager gửi cảnh báo theo mức độ (`critical` → PagerDuty/Slack, `warning` → Slack channel) kèm runbook xử lý sự cố.
