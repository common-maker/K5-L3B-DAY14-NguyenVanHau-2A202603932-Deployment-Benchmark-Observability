# Deployment Information

## Public URL
https://day14-production-agent-1qhn.onrender.com

## Platform
Render (Blueprint `render.yaml` — Free Web Service Docker + Free Key Value / Redis `day14-agent-redis`)

## Test Commands

### 1. Health Check (Liveness)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' "https://day14-production-agent-1qhn.onrender.com/health"
# Expected: 200
# Body: {"status":"ok","environment":"production"}
```

### 2. Readiness Check (Redis Connected)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' "https://day14-production-agent-1qhn.onrender.com/ready"
# Expected: 200
# Body: {"status":"ready"}
```

### 3. API Test (Without Key — Expected 401)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://day14-production-agent-1qhn.onrender.com/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
# Expected: 401
```

### 4. API Test (With Authentication — Expected 200)
```bash
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://day14-production-agent-1qhn.onrender.com/ask" \
  -H "X-API-Key: $AGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
# Expected: 200
```

## Environment Variables Set (Render Dashboard / Blueprint)
- `PORT` (tự động cấp bởi Render, Dockerfile lắng nghe `${PORT:-8000}`)
- `ENVIRONMENT` (`production`)
- `AGENT_API_KEY` (auto-generated secret trên Render, không commit vào Git)
- `REDIS_URL` (internal connectionString tự động liên kết từ service `day14-agent-redis`)
- `RATE_LIMIT_PER_MINUTE` (`10`)
- `DAILY_BUDGET_USD` (`10.0`)

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
