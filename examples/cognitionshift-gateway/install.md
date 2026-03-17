---
aeos: "0.1"
product: "CognitionShift Enterprise AI Gateway"
version: "0.1.0"
phase: install
estimated_duration: "30m"
risk_level: low
rollback_strategy: "Run phase: uninstall (docker compose down -v)"
required_tools:
  - name: docker
    version: ">=24.0"
    check: "docker --version"
  - name: docker compose
    version: ">=2.20"
    check: "docker compose version"
  - name: git
    check: "git --version"
  - name: curl
    check: "curl --version"
  - name: psql
    version: ">=16"
    check: "psql --version"
    note: "Only needed for verification steps; PostgreSQL runs in Docker"
required_access:
  - "Target server with SSH access"
  - "Internet access for Docker image pulls and model API calls"
  - "At least one model provider API key (OpenAI, Anthropic, or Google)"
environment:
  required:
    - name: OPENAI_API_KEY
      description: "OpenAI API key (or set ANTHROPIC_API_KEY or GOOGLE_API_KEY instead)"
      example: "sk-..."
    - name: SECRET_KEY
      description: "JWT signing key (random 64-char hex string)"
      example: "$(openssl rand -hex 32)"
  optional:
    - name: ANTHROPIC_API_KEY
      description: "Anthropic API key for Claude models"
    - name: GOOGLE_API_KEY
      description: "Google AI API key for Gemini models"
    - name: DOMAIN
      description: "Domain name for TLS. If unset, runs on localhost with self-signed cert."
      default: "localhost"
    - name: ADMIN_EMAIL
      description: "Initial admin account email"
      default: "admin@localhost"
    - name: ADMIN_PASSWORD
      description: "Initial admin account password"
      default: "changeme"
    - name: DB_PASSWORD
      description: "PostgreSQL password"
      default: "$(openssl rand -hex 16)"
    - name: REDIS_PASSWORD
      description: "Redis password"
      default: "$(openssl rand -hex 16)"
target_platforms:
  - "Ubuntu 22.04+"
  - "Ubuntu 24.04 LTS (recommended)"
  - "Amazon Linux 2023"
  - "Debian 12+"
  - "macOS 14+ (development only)"
minimum_resources:
  cpu: "4 vCPU"
  memory: "8 GB"
  storage: "50 GB SSD"
  recommended:
    cpu: "8 vCPU"
    memory: "16 GB"
    storage: "100 GB SSD"
---

# Install — CognitionShift Enterprise AI Gateway

This document installs the CognitionShift Enterprise AI Gateway on a single server using Docker Compose. This is the recommended deployment for evaluation, development, and small production deployments (under 500 users).

For Kubernetes-based production deployments, see `install-kubernetes.md`.

> **AEOS Notice:** This document follows the [Agent-Executable Operations Specification](https://github.com/CognitionShift/agent-executable-operations-spec). It is designed to be executed step-by-step by an AI agent or followed manually by a human operator. Every step includes preconditions, verification commands, and error recovery paths.

---

## step: Verify System Requirements

### preconditions
- platform: linux
- run: `nproc` output is >= 4
- run: `free -g | awk '/^Mem:/{print $2}'` output is >= 7
- run: `df -BG / | awk 'NR==2{print $4}' | tr -d 'G'` output is >= 40

### action

Check system resources and report:

```bash
echo "=== System Requirements Check ==="
echo "CPU cores: $(nproc)"
echo "Memory: $(free -h | awk '/^Mem:/{print $2}')"
echo "Disk free: $(df -h / | awk 'NR==2{print $4}')"
echo "OS: $(cat /etc/os-release | grep PRETTY_NAME | cut -d= -f2 | tr -d '"')"
echo "Kernel: $(uname -r)"
echo "Architecture: $(uname -m)"
```

### verify
- run: `nproc` output is >= 4
- run: `free -g | awk '/^Mem:/{print $2}'` output is >= 7

### on_failure
- pattern: "output is >= 4"
  recovery: "Server has fewer than 4 CPU cores. Minimum 4 vCPU required."
  escalate: true
- pattern: "output is >= 7"
  recovery: "Server has less than 8 GB RAM. Minimum 8 GB required (16 GB recommended)."
  escalate: true

---

## step: Install Docker

### preconditions
- platform: linux
- run: `which curl` exits 0

### action

<!-- if: `docker --version 2>/dev/null` exits 0 -->
Docker is already installed. Skip installation.
<!-- else -->
```bash
curl -fsSL https://get.docker.com | sh
sudo systemctl enable docker
sudo systemctl start docker
```

Add current user to docker group (avoids needing sudo for docker commands):

```bash
sudo usermod -aG docker $USER
# Apply group membership without logout
newgrp docker || true
```
<!-- endif -->

### verify
- run: `docker --version` exits 0
- run: `docker compose version` exits 0
- run: `docker info --format '{{.ServerVersion}}'` output is not empty

### on_failure
- pattern: "permission denied"
  recovery: |
    ```bash
    sudo usermod -aG docker $USER
    newgrp docker
    ```
  then: retry
- pattern: "Cannot connect to the Docker daemon"
  recovery: |
    ```bash
    sudo systemctl start docker
    ```
  then: retry
- pattern: ".*"
  recovery: "Docker installation failed. Check network connectivity and OS compatibility."
  escalate: true

---

## step: Clone Repository

### preconditions
- run: `git --version` exits 0
- run: `docker --version` exits 0

### action

```bash
cd /opt 2>/dev/null || cd ~
if [ -d "CognitionShift-EnterpriseAIGateway" ]; then
    echo "Repository already exists, pulling latest..."
    cd CognitionShift-EnterpriseAIGateway
    git pull
else
    git clone https://github.com/CognitionShift/CognitionShift-EnterpriseAIGateway.git
    cd CognitionShift-EnterpriseAIGateway
fi
```

### verify
- file: ./docker-compose.yml exists
- file: ./backend/app/main.py exists
- file: ./.env.example exists

### on_failure
- pattern: "Permission denied"
  recovery: |
    ```bash
    cd ~ && git clone https://github.com/CognitionShift/CognitionShift-EnterpriseAIGateway.git
    ```
  then: retry
- pattern: "Repository not found"
  recovery: "Check repository URL and access permissions."
  escalate: true

---

## step: Generate Environment Configuration

### preconditions
- file: ./docker-compose.yml exists
- file: ./.env.example exists

### action

Generate secure defaults for any unset variables, then create `.env`:

```bash
# Generate secrets if not set
export SECRET_KEY="${SECRET_KEY:-$(openssl rand -hex 32)}"
export DB_PASSWORD="${DB_PASSWORD:-$(openssl rand -hex 16)}"
export REDIS_PASSWORD="${REDIS_PASSWORD:-$(openssl rand -hex 16)}"
export ADMIN_EMAIL="${ADMIN_EMAIL:-admin@localhost}"
export ADMIN_PASSWORD="${ADMIN_PASSWORD:-changeme}"
export DOMAIN="${DOMAIN:-localhost}"

cat > .env << EOF
# CognitionShift Enterprise AI Gateway Configuration
# Generated: $(date -u +%Y-%m-%dT%H:%M:%SZ)

# Security
SECRET_KEY=${SECRET_KEY}
ADMIN_EMAIL=${ADMIN_EMAIL}
ADMIN_PASSWORD=${ADMIN_PASSWORD}

# Database
DATABASE_URL=postgresql://cognitionshift:${DB_PASSWORD}@postgres:5432/cognitionshift
DB_PASSWORD=${DB_PASSWORD}

# Redis
REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379
REDIS_PASSWORD=${REDIS_PASSWORD}

# Domain
DOMAIN=${DOMAIN}

# Model Providers (at least one required)
OPENAI_API_KEY=${OPENAI_API_KEY:-}
ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY:-}
GOOGLE_API_KEY=${GOOGLE_API_KEY:-}

# Logging
LOG_LEVEL=info
EOF

# Secure the .env file
chmod 600 .env
```

### verify
- file: ./.env exists
- run: `grep -c SECRET_KEY .env` output is "1"
- run: `grep -c DATABASE_URL .env` output is "1"
- run: `stat -c %a .env` output is "600"
- run: `grep -E '^(OPENAI_API_KEY|ANTHROPIC_API_KEY|GOOGLE_API_KEY)=.+' .env | wc -l` output is >= 1

### on_failure
- pattern: "output is >= 1"
  recovery: "No model provider API key configured. Set at least one of: OPENAI_API_KEY, ANTHROPIC_API_KEY, GOOGLE_API_KEY"
  escalate: true
- pattern: "Permission denied"
  recovery: |
    ```bash
    chmod 700 .
    ```
  then: retry

---

## step: Pull Docker Images

### preconditions
- run: `docker compose version` exits 0
- file: ./docker-compose.yml exists
- file: ./.env exists

### action

```bash
docker compose pull
```

### verify
- run: `docker compose config --images | wc -l` output is >= 3
- run: `docker compose pull --dry-run 2>&1 | grep -c "up to date\|Pulled"` output is >= 1

### on_failure
- pattern: "pull access denied"
  recovery: "Docker image pull failed. Check Docker Hub credentials or private registry access."
  escalate: true
- pattern: "no such host"
  recovery: "DNS resolution failed. Check internet connectivity."
  escalate: true
- pattern: "timeout"
  recovery: "Image pull timed out. Retry may succeed."
  then: retry
  max_retries: 3

---

## step: Start Infrastructure Services

Start PostgreSQL and Redis first, before the application.

### preconditions
- run: `docker compose version` exits 0
- file: ./.env exists

### action

```bash
# Start infrastructure only
docker compose up -d postgres redis

# Wait for PostgreSQL to be ready (up to 30 seconds)
echo "Waiting for PostgreSQL..."
for i in $(seq 1 30); do
    if docker compose exec -T postgres pg_isready -U cognitionshift 2>/dev/null; then
        echo "PostgreSQL is ready."
        break
    fi
    sleep 1
done

# Wait for Redis to be ready
echo "Waiting for Redis..."
for i in $(seq 1 15); do
    if docker compose exec -T redis redis-cli ping 2>/dev/null | grep -q PONG; then
        echo "Redis is ready."
        break
    fi
    sleep 1
done
```

### verify
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- run: `docker compose exec -T redis redis-cli ping` output contains "PONG"
- run: `docker compose ps postgres --format '{{.State}}'` output contains "running"
- run: `docker compose ps redis --format '{{.State}}'` output contains "running"

### on_failure
- pattern: "pg_isready.*no response"
  recovery: |
    ```bash
    docker compose logs postgres --tail=20
    docker compose restart postgres
    sleep 10
    ```
  then: retry
  max_retries: 2
- pattern: "PONG.*not found\|Connection refused"
  recovery: |
    ```bash
    docker compose restart redis
    sleep 5
    ```
  then: retry
- pattern: ".*"
  recovery: "Check docker compose logs for errors: `docker compose logs --tail=50`"
  escalate: true

---

## step: Run Database Migrations

### preconditions
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- step: "Start Infrastructure Services" completed

### action

```bash
# Run Alembic migrations via the backend container
docker compose run --rm backend alembic upgrade head
```

### verify
- run: `docker compose exec -T postgres psql -U cognitionshift -d cognitionshift -c "SELECT count(*) FROM alembic_version" -t` output contains "1"
- run: `docker compose exec -T postgres psql -U cognitionshift -d cognitionshift -c "SELECT tablename FROM pg_tables WHERE schemaname='public'" -t | wc -l` output is >= 10

### on_failure
- pattern: "database .* does not exist"
  recovery: |
    ```bash
    docker compose exec -T postgres createdb -U cognitionshift cognitionshift
    ```
  then: retry
- pattern: "already at head\|is up to date"
  action: continue
- pattern: "Can't locate revision"
  recovery: |
    ```bash
    docker compose run --rm backend alembic stamp head
    ```
  then: retry
  max_retries: 1
- pattern: ".*"
  recovery: "Migration failed. Check: `docker compose run --rm backend alembic history`"
  escalate: true

---

## step: Start Application Services

### preconditions
- step: "Run Database Migrations" completed
- run: `docker compose exec -T postgres pg_isready -U cognitionshift` exits 0
- run: `docker compose exec -T redis redis-cli ping` output contains "PONG"

### action

```bash
docker compose up -d
```

Wait for all services to be healthy:

```bash
echo "Waiting for services to start..."
sleep 15

# Check each service
for service in backend frontend nginx; do
    state=$(docker compose ps $service --format '{{.State}}' 2>/dev/null)
    echo "$service: $state"
done
```

### verify
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"
- run: `curl -sf --max-time 15 http://localhost:8000/api/v1/health` exits 0
- run: `curl -s --max-time 15 http://localhost:8000/api/v1/health | grep -o '"status":"healthy"'` output contains "healthy"
- port: 443 is available
- port: 80 is available

### on_failure
- pattern: "Connection refused.*8000"
  recovery: |
    ```bash
    docker compose logs backend --tail=30
    docker compose restart backend
    sleep 10
    ```
  then: retry
  max_retries: 2
- pattern: "port.*already in use"
  recovery: "Port 80 or 443 is already in use. Stop the existing service or configure a different port."
  escalate: true
- pattern: ".*"
  recovery: |
    Check all service logs:
    ```bash
    docker compose logs --tail=30
    ```
  escalate: true

---

## step: Create Admin Account

### preconditions
- run: `curl -sf http://localhost:8000/api/v1/health` exits 0
- env: ADMIN_EMAIL is set
- env: ADMIN_PASSWORD is set

### action

```bash
# Register initial admin account
curl -sf -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d "{
    \"email\": \"${ADMIN_EMAIL}\",
    \"password\": \"${ADMIN_PASSWORD}\",
    \"name\": \"Admin\"
  }" | jq .
```

### verify
- run: `curl -sf -X POST http://localhost:8000/api/v1/auth/login -H "Content-Type: application/json" -d "{\"email\":\"${ADMIN_EMAIL}\",\"password\":\"${ADMIN_PASSWORD}\"}" | jq -r '.data.token'` output is not empty

### on_failure
- pattern: "already exists\|duplicate"
  action: continue
- pattern: "Connection refused"
  recovery: "Backend is not responding. Check: `docker compose logs backend --tail=20`"
  escalate: true

---

## step: Verify Model Provider Connectivity

### preconditions
- run: `curl -sf http://localhost:8000/api/v1/health` exits 0

### action

```bash
# Login and get token
TOKEN=$(curl -sf -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"${ADMIN_EMAIL}\",\"password\":\"${ADMIN_PASSWORD}\"}" \
  | jq -r '.data.token')

# List available models
echo "=== Available Models ==="
curl -sf http://localhost:8000/api/v1/models \
  -H "Authorization: Bearer $TOKEN" | jq '.data[] | {id, display_name, provider}'

# Test a simple completion
echo ""
echo "=== Test Completion ==="
curl -sf -X POST http://localhost:8000/api/v1/conversations \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Install Verification"}' | jq -r '.data.id'
```

### verify
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.status'` output is "healthy"

### on_failure
- pattern: "No models available\|models.*empty"
  recovery: "No model provider API keys configured. Set OPENAI_API_KEY, ANTHROPIC_API_KEY, or GOOGLE_API_KEY in .env and restart."
  escalate: true
- pattern: "invalid.*key\|authentication"
  recovery: "Model provider API key is invalid. Verify the key is correct and has API access."
  escalate: true

---

## step: Final Verification

### preconditions
- step: "Start Application Services" completed
- step: "Create Admin Account" completed

### action

Run a comprehensive health check:

```bash
echo "============================================"
echo "  CognitionShift Enterprise AI Gateway"
echo "  Installation Complete"
echo "============================================"
echo ""
echo "Health Check:"
curl -s http://localhost:8000/api/v1/health/detailed | jq '.data'
echo ""
echo "System Version:"
curl -s http://localhost:8000/api/v1/system/version | jq '.data'
echo ""
echo "Access Points:"
echo "  Web UI:  https://${DOMAIN:-localhost}"
echo "  API:     https://${DOMAIN:-localhost}/api/v1/"
echo "  Health:  https://${DOMAIN:-localhost}/api/v1/health"
echo ""
echo "Admin Login:"
echo "  Email:    ${ADMIN_EMAIL}"
echo "  Password: (as configured)"
echo ""
echo "Next Steps:"
echo "  1. Log in to the web UI"
echo "  2. Configure model providers in Admin > Models"
echo "  3. Set up content safety policies in Admin > Content Policy"
echo "  4. Create users or configure SSO"
echo "  5. See: configure.md for post-install configuration"
echo "============================================"
```

### verify
- run: `curl -sf http://localhost:8000/api/v1/health` exits 0
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.database'` output is "true"
- run: `curl -sf http://localhost:8000/api/v1/health/detailed | jq -r '.data.checks.redis'` output is "true"
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"
- port: 80 is available
- port: 443 is available

### on_failure
- pattern: "database.*false"
  recovery: "Database check failing. Run: `docker compose logs postgres --tail=20`"
  escalate: true
- pattern: "redis.*false"
  recovery: "Redis check failing. Run: `docker compose logs redis --tail=20`"
  escalate: true
- pattern: ".*"
  recovery: "Installation verification failed. Check: `docker compose logs --tail=50`"
  escalate: true
