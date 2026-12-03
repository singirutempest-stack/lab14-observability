# Runbook: HighErrorRate

**What it means:** more than 2% of requests to lab14-app returned 5xx for 1 minute.

**Impact:** users get errors (503) from /api/orders.

**Check, in order:**
1. Prometheus: `job:http_errors:ratio_rate1m{job="lab14-app"}`
2. By route: `sum by (route, status) (rate(http_requests_total{job="lab14-app"}[1m]))`
3. Loki: `{service="lab14-app"} | json | status >= 500`
4. Take one request_id and search it: `{service="lab14-app"} |= "<request_id>"`
5. `docker compose ps` and `docker compose logs --tail 50 lab14-app`

**Fix:** roll back the last change. In this lab: `curl -X POST "http://localhost:8000/chaos?error_rate=0"`

**Escalate to:** the service owner / course instructor if the ratio stays above 2% for 15 minutes.
