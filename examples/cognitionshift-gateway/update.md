---
aeos: "0.1"
product: "CognitionShift Enterprise AI Gateway"
version: "0.1.0"
phase: update
estimated_duration: "15m"
risk_level: medium
rollback_strategy: "Restore from pre-update backup and revert to previous Docker images"
required_tools:
  - name: docker
    check: "docker --version"
  - name: docker compose
    check: "docker compose version"
  - name: git
    check: "git --version"
  - name: curl
    check: "curl --version"
environment:
  required:
    - name: ADMIN_EMAIL
      description: "Admin account email for health verification"
    - name: ADMIN_PASSWORD
      description: "Admin account password"
---

# Update — CognitionShift Enterprise AI Gateway

Apply software updates with minimal downtime. This process handles code updates, database migrations, and service restarts.

> **AEOS Notice:** This document follows the [Agent-Executable Operations Specification](https://github.com/CognitionShift/agent-executable-operations-spec). Every step includes rollback procedures. If any step fails, execute rollback steps in reverse order.

---

## step: Pre-Update Health Check

### preconditions
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"

### action

```bash
echo "=== Pre-Update Health ==="
curl -s http://localhost:8000/api/v1/health/detailed | jq '.data'

echo ""
echo "=== Current Version ==="
curl -s http://localhost:8000/api/v1/system/version | jq '.data'
git log --oneline -1
```

### verify
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.status'` output is "healthy"

### on_failure
- pattern: "healthy.*not found\|degraded"
  recovery: "System is not healthy before update. Fix existing issues before updating."
  escalate: true

---

## step: Create Database Backup

### preconditions
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- step: "Pre-Update Health Check" completed

### action

```bash
BACKUP_FILE="backup-$(date +%Y%m%d-%H%M%S).sql"
docker compose exec -T postgres pg_dump -U cognitionshift -Fc cognitionshift > "${BACKUP_FILE}"
echo "Backup created: ${BACKUP_FILE} ($(du -h ${BACKUP_FILE} | cut -f1))"
```

### verify
- run: `ls -la backup-*.sql | tail -1 | awk '{print $5}'` output is >= 1000
- run: `file backup-*.sql | tail -1` output contains "PostgreSQL"

### on_failure
- pattern: "Permission denied"
  recovery: |
    ```bash
    sudo chown $(whoami) .
    ```
  then: retry
- pattern: ".*"
  recovery: "Database backup failed. Do not proceed with update."
  escalate: true

---

## step: Pull Latest Code

### preconditions
- step: "Create Database Backup" completed
- run: `git status --porcelain | wc -l` output is "0"

### action

```bash
# Record current commit for rollback
PREVIOUS_COMMIT=$(git rev-parse HEAD)
echo "Current commit: ${PREVIOUS_COMMIT}"
echo "${PREVIOUS_COMMIT}" > .previous-commit

# Pull latest
git pull origin main
echo "Updated to: $(git rev-parse HEAD)"
echo "Changes: $(git log ${PREVIOUS_COMMIT}..HEAD --oneline | wc -l) commits"
```

### verify
- file: ./.previous-commit exists
- run: `git log --oneline -1` output is not empty

### on_failure
- pattern: "local changes"
  recovery: |
    ```bash
    git stash
    git pull origin main
    ```
  then: retry
- pattern: "merge conflict"
  recovery: |
    ```bash
    git merge --abort
    git reset --hard origin/main
    ```
  then: retry
  max_retries: 1

### rollback
```bash
git checkout $(cat .previous-commit)
```

---

## step: Pull Updated Docker Images

### preconditions
- step: "Pull Latest Code" completed

### action

```bash
# Tag current images for rollback
for service in backend frontend; do
    current_image=$(docker compose images $service --format '{{.Repository}}:{{.Tag}}')
    if [ -n "$current_image" ]; then
        docker tag "$current_image" "${current_image}-pre-update" 2>/dev/null || true
    fi
done

# Pull new images
docker compose pull
```

### verify
- run: `docker compose pull --dry-run 2>&1 | wc -l` output is >= 1

### on_failure
- pattern: "pull access denied\|not found"
  recovery: "Image pull failed. Check registry credentials and image tags."
  escalate: true
- pattern: "timeout"
  then: retry
  max_retries: 3

---

## step: Apply Database Migrations

### preconditions
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- step: "Create Database Backup" completed
- step: "Pull Latest Code" completed

### action

```bash
# Check if there are pending migrations
docker compose run --rm backend alembic check 2>&1 || echo "Migrations pending..."

# Apply migrations
docker compose run --rm backend alembic upgrade head
```

### verify
- run: `docker compose run --rm backend alembic check 2>&1` output contains "up to date"

### on_failure
- pattern: "already at head\|up to date"
  action: continue
- pattern: "Can't locate revision"
  recovery: "Migration history mismatch. This requires manual intervention."
  escalate: true
- pattern: ".*"
  recovery: |
    Restore database from backup:
    ```bash
    LATEST_BACKUP=$(ls -t backup-*.sql | head -1)
    docker compose exec -T postgres dropdb -U cognitionshift cognitionshift
    docker compose exec -T postgres createdb -U cognitionshift cognitionshift
    docker compose exec -T postgres pg_restore -U cognitionshift -d cognitionshift < "${LATEST_BACKUP}"
    ```
  escalate: true

### rollback
```bash
docker compose run --rm backend alembic downgrade -1
```

---

## step: Restart Services

### preconditions
- step: "Apply Database Migrations" completed
- step: "Pull Updated Docker Images" completed

### action

```bash
# Rolling restart — infrastructure stays up, application restarts
docker compose up -d --force-recreate backend frontend nginx

# Wait for services
echo "Waiting for services to start..."
sleep 15
```

### verify
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"
- run: `curl -sf --max-time 15 http://localhost:8000/api/v1/health` exits 0
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.status'` output is "healthy"

### on_failure
- pattern: "Connection refused\|unhealthy"
  recovery: |
    ```bash
    docker compose logs backend --tail=30
    docker compose restart backend
    sleep 15
    ```
  then: retry
  max_retries: 2
- pattern: ".*"
  recovery: "Services failed to start after update. Initiating rollback."
  escalate: true

### rollback
```bash
# Revert to previous code
git checkout $(cat .previous-commit)
# Rebuild and restart
docker compose up -d --force-recreate backend frontend nginx
sleep 15
```

---

## step: Post-Update Verification

### preconditions
- step: "Restart Services" completed

### action

```bash
echo "=== Post-Update Health ==="
curl -s http://localhost:8000/api/v1/health/detailed | jq '.data'

echo ""
echo "=== Updated Version ==="
curl -s http://localhost:8000/api/v1/system/version | jq '.data'
git log --oneline -1

echo ""
echo "=== Model Providers ==="
TOKEN=$(curl -sf -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"${ADMIN_EMAIL}\",\"password\":\"${ADMIN_PASSWORD}\"}" \
  | jq -r '.data.token')
curl -sf http://localhost:8000/api/v1/models \
  -H "Authorization: Bearer $TOKEN" | jq '.data | length' | xargs -I{} echo "Models available: {}"

echo ""
echo "Update complete."

# Clean up rollback artifacts
rm -f .previous-commit
```

### verify
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.status'` output is "healthy"
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.database'` output is "true"
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.redis'` output is "true"

### on_failure
- pattern: ".*"
  recovery: "Post-update checks failed. Review the specific failure and determine if rollback is needed."
  escalate: true
