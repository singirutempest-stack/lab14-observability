# Runbook: AppDown

**What it means:** Prometheus cannot scrape lab14-app, or there is no target at all, for 30 seconds.

**Impact:** the service is unavailable to all users.

**Check, in order:**
1. `docker compose ps lab14-app`
2. Prometheus: `up{job="lab14-app"}` and Status > Target health
3. `docker compose logs --tail 50 lab14-app`
4. `curl -s localhost:8000/healthz`

**Fix:** `docker compose start lab14-app` (or `docker compose up -d --build lab14-app`).

**Escalate to:** the service owner / course instructor if the app does not stay up.
