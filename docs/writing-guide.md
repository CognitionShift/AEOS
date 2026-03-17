# AEOS Writing Guide

How to write good AEOS documents. This guide covers patterns, anti-patterns, and practical advice for documentation authors.

---

## The Mindset Shift

Traditional docs answer: *"What should someone do?"*

AEOS docs answer: *"What should someone do, how do they know it worked, and what do they do when it doesn't?"*

That third part — the failure paths — is what makes AEOS documents executable. An agent can follow a happy path. What it can't do is improvise when something goes wrong. Your job as an author is to anticipate the failure modes and provide concrete recovery paths.

---

## Writing Good Preconditions

### Be Specific, Not Descriptive

❌ **Bad:**
```markdown
### preconditions
- PostgreSQL is installed and running
- You have admin access to the database
```

An agent can't evaluate "you have admin access." A human has to stop and think about what that means.

✅ **Good:**
```markdown
### preconditions
- run: `pg_isready -h $DB_HOST -p $DB_PORT` exits 0
- run: `psql $DATABASE_URL -c "SELECT 1"` exits 0
- env: DATABASE_URL is set
```

Concrete commands. Binary outcomes. No judgment calls.

### Check What Matters, Skip What Doesn't

Don't check things that are obviously true from prior steps. If Step 3 installs Docker and Step 5 uses Docker, you don't need `docker --version` in Step 5's preconditions — use `step: "Install Docker" completed` instead.

But **do** check external state that might have changed. Network connectivity, service availability, and disk space can change between steps.

### Order Preconditions by Cost

Put fast checks first (env vars, file existence) and slow checks last (network requests, service health). If the fast check fails, the agent skips the slow ones.

```markdown
### preconditions
- env: API_KEY is set                              # instant
- file: ./config.yaml exists                       # instant
- run: `docker ps` exits 0                         # fast
- run: `curl -sf http://localhost:8000/health` exits 0  # slow (network)
```

---

## Writing Good Actions

### One Concern Per Step

❌ **Bad:**
```markdown
## step: Set Up Everything

### action
```bash
# Install dependencies
apt-get install -y postgresql redis nginx
# Configure database
createdb myapp
psql myapp < schema.sql
# Configure nginx
cp nginx.conf /etc/nginx/sites-available/myapp
nginx -t && systemctl reload nginx
# Start application
docker compose up -d
```
```

If nginx config fails, what happened to the database? If Docker fails, do you need to undo nginx? Everything is tangled.

✅ **Good:** Split into separate steps — "Install Dependencies", "Configure Database", "Configure Nginx", "Start Application." Each step is independently verifiable and recoverable.

### Make Actions Idempotent

This is the single most important rule. Every action must be safe to run twice.

| Instead of... | Use... |
|---------------|--------|
| `createdb myapp` | `createdb myapp 2>/dev/null \|\| true` or check in preconditions |
| `docker run --name app ...` | `docker compose up -d` (idempotent by design) |
| `mkdir /data` | `mkdir -p /data` |
| `INSERT INTO config VALUES (...)` | `INSERT INTO config VALUES (...) ON CONFLICT DO NOTHING` |
| `apt install package` | `apt install -y package` (idempotent) |

If you can't make an action idempotent, check for existing state in preconditions:

```markdown
### preconditions
- run: `psql $DATABASE_URL -c "SELECT 1 FROM pg_database WHERE datname='myapp'" | grep -c 1` output is "0"
```

This precondition only passes if the database doesn't exist yet. If it exists, the step is skipped.

### Use Environment Variables for Everything Configurable

Never hardcode values that might differ between environments:

❌ `curl http://localhost:8080/health`
✅ `curl http://localhost:${APP_PORT:-8080}/health`

❌ `psql -h db.production.internal`
✅ `psql -h $DB_HOST`

The manifest's `environment` section documents every variable. The action uses them.

### Explain Between Code Blocks (for Humans)

Text between code blocks helps humans understand *why*. Agents skip it and just execute the code blocks in order.

```markdown
### action

Start the database first because the application depends on it:

```bash
docker compose up -d postgres
```

Wait for it to accept connections before starting the app:

```bash
for i in $(seq 1 30); do
    pg_isready -h localhost -p 5432 && break
    sleep 1
done
```

Now start the application:

```bash
docker compose up -d app
```
```

---

## Writing Good Verifications

### Test the Outcome, Not the Process

❌ **Bad:**
```markdown
### verify
- run: `docker compose up -d` exits 0
```

This re-runs the action. That's not verification — that's hoping the second try works.

✅ **Good:**
```markdown
### verify
- run: `docker compose ps --format '{{.Status}}' | grep -c Up` output is >= 3
- run: `curl -sf http://localhost:8080/health` exits 0
```

Verify the *result* of the action, not the action itself.

### Be Precise About Expected Output

❌ Vague: `output is not empty`
✅ Specific: `output contains "healthy"`
✅ Specific: `output is "3"`
✅ Specific: `output is >= 1`

The more precise your verification, the fewer false positives and the earlier you catch real failures.

### Include Multiple Verification Points

One check can pass while something is subtly broken. Multiple checks catch more problems:

```markdown
### verify
- run: `docker compose ps --format '{{.State}}' | grep -v running | wc -l` output is "0"
- run: `curl -sf http://localhost:8080/health` exits 0
- run: `curl -s http://localhost:8080/health | jq -r '.database'` output is "connected"
- run: `curl -s http://localhost:8080/health | jq -r '.redis'` output is "connected"
```

---

## Writing Good Failure Handlers

### Cover the Common Cases First

List failure patterns from most common to least common. The catch-all (`".*"`) goes last.

```markdown
### on_failure
- pattern: "port already in use"           # Very common
  recovery: ...
  then: retry

- pattern: "connection refused"             # Common
  recovery: ...
  then: retry

- pattern: "permission denied"              # Occasional
  recovery: ...
  escalate: true

- pattern: ".*"                             # Catch-all
  recovery: "Unexpected error. Check logs."
  escalate: true
```

### Recovery Should Be Concrete

❌ **Bad:**
```markdown
- pattern: "connection refused"
  recovery: "Fix the connection issue and try again"
  escalate: true
```

An agent can't "fix the connection issue." A human reading this is annoyed.

✅ **Good:**
```markdown
- pattern: "connection refused"
  recovery: |
    Check if the service is running:
    ```bash
    docker compose ps postgres
    docker compose logs postgres --tail=10
    docker compose restart postgres
    sleep 10
    ```
  then: retry
  max_retries: 2
```

### Use `action: continue` for Known-Safe "Errors"

Some "errors" aren't errors:

```markdown
- pattern: "already exists"
  action: continue

- pattern: "already at head"
  action: continue

- pattern: "no changes detected"
  action: continue
```

These are idempotency signals — the desired state already exists. Don't escalate them.

### Know When to Escalate

`escalate: true` means "a human needs to see this." Use it for:
- Data loss risk
- Security-sensitive failures
- Problems that require judgment (not just commands)
- Failures that persist after retry

Don't escalate for transient errors that retry can fix.

---

## Writing Conditional Actions

### Keep Conditions Simple

Conditions should be simple comparisons against environment variables or command outputs:

✅ **Good:**
```markdown
<!-- if: $DEPLOY_ENV == "production" -->
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```
<!-- else -->
```bash
docker compose up -d
```
<!-- endif -->
```

❌ **Bad:** Complex boolean logic, nested conditions, or conditions that require evaluating arbitrary expressions. If your conditions are getting complex, split into separate steps with platform/environment preconditions.

### Platform-Specific Steps

For platform differences, prefer separate steps over complex conditionals:

```markdown
## step: Install Docker (Linux)

### preconditions
- platform: linux
- run: `docker --version 2>&1` exits non-zero

### action
```bash
curl -fsSL https://get.docker.com | sh
```

## step: Install Docker (macOS)

### preconditions
- platform: darwin
- run: `docker --version 2>&1` exits non-zero

### action
```bash
brew install --cask docker
open /Applications/Docker.app
echo "Waiting for Docker Desktop to start..."
while ! docker info >/dev/null 2>&1; do sleep 2; done
```
```

This is clearer than one step with platform conditionals.

---

## Writing Monitor Blocks

Monitors are for the `operate` phase — periodic checks that run during normal operations.

### Set Appropriate Intervals

| Check | Suggested Interval |
|-------|-------------------|
| Application health | 1–5 minutes |
| Disk space | 30–60 minutes |
| Certificate expiry | 12–24 hours |
| Security updates | 24 hours |
| Backup verification | 24 hours |

### Escalation Thresholds

Don't escalate on the first failure. Transient blips happen.

```markdown
### on_degraded
- pattern: "health check failed"
  recovery: |
    ```bash
    docker compose restart app
    sleep 10
    ```
  then: recheck
  escalate_after: 3 failures    # Only alert after 3 consecutive failures
```

The `escalate_after` field prevents alert fatigue from transient issues.

---

## Writing Troubleshooting Trees

### Start with Symptoms, Not Causes

Users report symptoms ("it's slow"), not causes ("the connection pool is exhausted"). Start your troubleshooting section from what someone observes:

```markdown
## troubleshoot: Slow Response Times

### symptoms
- API responses take >5 seconds
- Users report "loading" spinner for extended periods
- Health check passes but p95 latency is elevated
```

### Diagnostic Steps Should Be Non-Destructive

Troubleshooting steps should observe, not change. Collect information first, then propose a fix:

```markdown
### diagnostic_steps

1. **Check application metrics**
   - run: `curl -s http://localhost:8080/metrics | grep response_time`
   - Note the p95 and p99 values

2. **Check database connections**
   - run: `psql $DATABASE_URL -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active'"`
   - if count > 50: connection pool may be exhausted

3. **Check resource usage**
   - run: `docker stats --no-stream`
   - if any container >80% CPU or >90% memory: resource constraint identified
```

---

## Common Patterns

### The "Generate Config" Pattern

When a step creates a configuration file, show the template clearly:

```markdown
### action

```bash
cat > config.yaml << 'EOF'
server:
  port: ${APP_PORT:-8080}
  host: 0.0.0.0
database:
  url: ${DATABASE_URL}
redis:
  url: ${REDIS_URL}
EOF
```
```

### The "Wait for Ready" Pattern

Services take time to start. Don't use `sleep 30` — poll for readiness:

```bash
echo "Waiting for service..."
for i in $(seq 1 60); do
    if curl -sf http://localhost:8080/health >/dev/null 2>&1; then
        echo "Service is ready."
        break
    fi
    if [ $i -eq 60 ]; then
        echo "Timeout waiting for service."
        exit 1
    fi
    sleep 1
done
```

### The "Backup Before Change" Pattern

For update and configure phases, always back up before modifying:

```markdown
## step: Update Configuration

### preconditions
- file: ./config.yaml exists

### action

```bash
# Backup current config
cp config.yaml config.yaml.bak.$(date +%Y%m%d%H%M%S)

# Apply changes
sed -i 's/old_value/new_value/' config.yaml
```

### rollback
```bash
LATEST_BACKUP=$(ls -t config.yaml.bak.* | head -1)
cp "$LATEST_BACKUP" config.yaml
```
```

---

## Anti-Patterns

| Don't Do This | Do This Instead |
|---------------|-----------------|
| `sleep 30` with no readiness check | Poll for readiness in a loop with timeout |
| Hardcoded IPs or hostnames | Environment variables |
| Multi-concern steps ("set up everything") | One concern per step |
| Verify by re-running the action | Verify by checking the outcome |
| `echo "Done!"` as the only verification | Concrete health checks |
| Assume a clean environment | Check preconditions and handle existing state |
| Catch-all with `then: retry` | Catch-all should escalate — unknown errors shouldn't auto-retry |
| Secrets in the document | Environment variable references |
| Prose instructions in `recovery:` | Executable code blocks in `recovery:` |
| Platform detection inside scripts | Platform preconditions on steps |

---

## Checklist

Before publishing an AEOS document, verify:

- [ ] Manifest lists all required tools with `check` commands
- [ ] All required environment variables are documented
- [ ] Every step has preconditions, action, verify, and on_failure
- [ ] All actions are idempotent (safe to run twice)
- [ ] Verifications test outcomes, not actions
- [ ] Failure patterns cover the common cases
- [ ] The catch-all pattern escalates (doesn't silently retry)
- [ ] No secrets or credentials in the document
- [ ] Conditional actions have an `else` branch or clear default
- [ ] Update steps have `### rollback` sections
- [ ] A human can read and follow this without any AEOS knowledge
