---
aeos: "0.1"
product: "CognitionShift Enterprise AI Gateway"
version: "0.1.0"
phase: operate
estimated_duration: "ongoing"
risk_level: low
required_tools:
  - name: docker
    check: "docker --version"
  - name: docker compose
    check: "docker compose version"
  - name: curl
    check: "curl --version"
  - name: jq
    check: "jq --version"
environment:
  required:
    - name: ADMIN_EMAIL
      description: "Admin account email"
    - name: ADMIN_PASSWORD
      description: "Admin account password"
---

# Operate — CognitionShift Enterprise AI Gateway

Ongoing operational procedures for monitoring, maintaining, and managing the gateway.

> **AEOS Notice:** This document follows the [Agent-Executable Operations Specification](https://github.com/CognitionShift/agent-executable-operations-spec). Monitor blocks define periodic automated checks. Steps define on-demand operational procedures.

---

## monitor: Platform Health

### schedule
interval: 5m

### check
- run: `curl -sf --max-time 10 http://localhost:8000/api/v1/health` exits 0
- run: `curl -sf --max-time 10 http://localhost:8000/api/v1/health/detailed | jq -r '.data.status'` output is "healthy"
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"

### on_degraded
- pattern: "database.*false\|database.*unhealthy"
  recovery: |
    ```bash
    docker compose restart postgres
    sleep 15
    docker compose exec -T postgres pg_isready -U cognitionshift
    ```
  then: recheck
  escalate_after: 3 failures

- pattern: "redis.*false\|redis.*unhealthy"
  recovery: |
    ```bash
    docker compose restart redis
    sleep 5
    ```
  then: recheck
  escalate_after: 2 failures

- pattern: "Connection refused\|curl.*failed"
  recovery: |
    ```bash
    docker compose up -d
    sleep 15
    ```
  then: recheck
  escalate_after: 2 failures

---

## monitor: Model Provider Health

### schedule
interval: 15m

### check
- run: `curl -sf --max-time 15 http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.providers | to_entries[] | select(.value == false) | .key'` output is empty

### on_degraded
- pattern: "openai"
  recovery: "OpenAI provider is down. Check https://status.openai.com/ — fallback models will handle traffic."
  escalate_after: 6 failures

- pattern: "anthropic"
  recovery: "Anthropic provider is down. Check https://status.anthropic.com/ — fallback models will handle traffic."
  escalate_after: 6 failures

- pattern: "google"
  recovery: "Google provider is down. Fallback models will handle traffic."
  escalate_after: 6 failures

---

## monitor: Disk Space

### schedule
interval: 1h

### check
- run: `df --output=pcent / | tail -1 | tr -d ' %'` output is <= 80
- run: `docker system df --format '{{.Size}}' | head -1` output is not empty

### on_degraded
- pattern: "output is <= 80"
  recovery: |
    ```bash
    # Clean up Docker resources
    docker system prune -f --volumes
    # Clean old logs
    docker compose logs --tail=0  # truncate
    find /var/lib/docker/containers/ -name "*-json.log" -size +100M -exec truncate -s 0 {} \;
    ```
  then: recheck
  escalate_after: 2 failures

---

## monitor: Certificate Expiry

### schedule
interval: 24h

### check
- run: `echo | openssl s_client -servername ${DOMAIN:-localhost} -connect localhost:443 2>/dev/null | openssl x509 -noout -dates 2>/dev/null | grep notAfter | cut -d= -f2` output is not empty
- run: `echo | openssl s_client -servername ${DOMAIN:-localhost} -connect localhost:443 2>/dev/null | openssl x509 -noout -checkend 1209600 2>/dev/null` exits 0

### on_degraded
- pattern: "Certificate will expire"
  recovery: "TLS certificate expires within 14 days. Renew via certbot or your certificate provider."
  escalate: true

---

## step: View Service Status

### preconditions
- run: `docker compose version` exits 0

### action

```bash
echo "=== Service Status ==="
docker compose ps

echo ""
echo "=== Resource Usage ==="
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}"

echo ""
echo "=== Health Check ==="
curl -s http://localhost:8000/api/v1/health/detailed | jq '.data'

echo ""
echo "=== Version ==="
curl -s http://localhost:8000/api/v1/system/version | jq '.data'
```

### verify
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"

### on_failure
- pattern: ".*"
  recovery: "One or more services are not running. Check: `docker compose logs --tail=20`"
  escalate: true

---

## step: View Recent Logs

### preconditions
- run: `docker compose version` exits 0

### action

```bash
# Show last 50 lines from all services
docker compose logs --tail=50 --timestamps

# Or target specific services:
# docker compose logs backend --tail=50 --timestamps
# docker compose logs postgres --tail=50 --timestamps
```

### verify
- run: `docker compose logs --tail=1 | wc -l` output is >= 1

---

## step: Restart Application

Use when the application is behaving unexpectedly but infrastructure is healthy.

### preconditions
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- run: `docker compose exec -T redis redis-cli ping` output contains "PONG"

### action

```bash
# Restart application services only (not database/redis)
docker compose restart backend frontend nginx

# Wait for health
sleep 15
```

### verify
- run: `curl -sf --max-time 15 http://localhost:8000/api/v1/health` exits 0
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"

### on_failure
- pattern: "Connection refused"
  recovery: |
    ```bash
    docker compose down
    docker compose up -d
    sleep 20
    ```
  then: retry
  max_retries: 1

---

## step: Rotate Credentials

### preconditions
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"
- file: ./.env exists

### action

```bash
# Generate new secrets
NEW_SECRET_KEY=$(openssl rand -hex 32)
NEW_DB_PASSWORD=$(openssl rand -hex 16)
NEW_REDIS_PASSWORD=$(openssl rand -hex 16)

# Update .env
sed -i "s/^SECRET_KEY=.*/SECRET_KEY=${NEW_SECRET_KEY}/" .env
sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=${NEW_DB_PASSWORD}/" .env
sed -i "s/^REDIS_PASSWORD=.*/REDIS_PASSWORD=${NEW_REDIS_PASSWORD}/" .env

# Update DATABASE_URL with new password
sed -i "s|postgresql://cognitionshift:.*@|postgresql://cognitionshift:${NEW_DB_PASSWORD}@|" .env

# Update REDIS_URL with new password
sed -i "s|redis://:.*@|redis://:${NEW_REDIS_PASSWORD}@|" .env

# Update PostgreSQL password
docker compose exec -T postgres psql -U cognitionshift -c "ALTER USER cognitionshift PASSWORD '${NEW_DB_PASSWORD}';"

# Update Redis password
docker compose exec -T redis redis-cli CONFIG SET requirepass "${NEW_REDIS_PASSWORD}"

# Restart to pick up new credentials
docker compose restart backend
sleep 15
```

### verify
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.database'` output is "true"
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.redis'` output is "true"

### on_failure
- pattern: "authentication failed"
  recovery: "Credential rotation partially failed. Restore .env from backup and restart all services."
  escalate: true

---

## troubleshoot: Application Not Responding

### symptoms
- Health check returns non-200 or times out
- Users report "502 Bad Gateway" or "Connection refused"

### diagnostic_steps

1. **Check if containers are running**
   - run: `docker compose ps`
   - if any container shows "Exit" or "Restarting": check logs for that container
   - if all containers show "running": continue to step 2

2. **Check backend logs**
   - run: `docker compose logs backend --tail=30`
   - if output contains "OutOfMemoryError": increase backend memory limit in docker-compose.yml
   - if output contains "Connection refused.*postgres": PostgreSQL is down, restart it
   - if output contains "Connection refused.*redis": Redis is down, restart it
   - if output contains "No module named": dependency issue, rebuild: `docker compose build backend`
   - if no obvious error: continue to step 3

3. **Check resource exhaustion**
   - run: `docker stats --no-stream`
   - if any container shows >90% memory: increase limits or restart
   - run: `df -h /`
   - if disk usage >90%: free space (see monitor: Disk Space)

4. **Check network**
   - run: `docker compose exec -T backend curl -sf http://postgres:5432` (expect connection, may get non-HTTP response)
   - if "Name or service not known": Docker networking issue, `docker compose down && docker compose up -d`

---

## troubleshoot: High Response Latency

### symptoms
- Users report slow responses
- Time to first token >5 seconds consistently

### diagnostic_steps

1. **Check model provider latency**
   - run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq '.data.checks'`
   - if providers show degraded: the issue is upstream, not the gateway

2. **Check database query performance**
   - run: `docker compose exec -T postgres psql -U cognitionshift -d cognitionshift -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active'"`
   - if active queries >20: possible connection pool exhaustion
   - run: `docker compose exec -T postgres psql -U cognitionshift -d cognitionshift -c "SELECT query, now() - query_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query_start < now() - interval '5 seconds' ORDER BY duration DESC LIMIT 5"`
   - if long-running queries found: investigate and optimize

3. **Check Redis**
   - run: `docker compose exec -T redis redis-cli info memory | grep used_memory_human`
   - run: `docker compose exec -T redis redis-cli info clients | grep connected_clients`
   - if memory >70% of available: flush caches `docker compose exec -T redis redis-cli FLUSHDB`

4. **Check concurrent streams**
   - run: `docker compose exec -T redis redis-cli keys "streams:active:*" | wc -l`
   - if >50 active streams: may need to scale backend workers
