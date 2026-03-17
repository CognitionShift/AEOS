# AEOS Specification v0.1.0-draft

## 1. Document Structure

An AEOS document is a Markdown file organized into **phases** and **steps**. Each phase covers a stage of the operational lifecycle. Each step is an atomic unit of work.

### 1.1 Manifest Header

Every AEOS document begins with a YAML front matter block — the **manifest**. This provides metadata that agents and humans use to understand scope, prerequisites, and risk before execution begins.

```yaml
---
aeos: "0.1"
product: "Example Product"
version: "1.0.0"
phase: install
estimated_duration: "30m"
risk_level: low | medium | high | critical
rollback_strategy: "Run phase: uninstall"
required_tools:
  - name: docker
    version: ">=24.0"
    check: "docker --version"
  - name: psql
    version: ">=16"
    check: "psql --version"
  - name: curl
    check: "curl --version"
required_access:
  - "SSH access to target server"
  - "Docker Hub pull access (or private registry)"
environment:
  required:
    - name: DATABASE_URL
      description: "PostgreSQL connection string"
      example: "postgresql://user:pass@localhost:5432/mydb"
    - name: REDIS_URL
      description: "Redis connection string"
      example: "redis://localhost:6379"
  optional:
    - name: LOG_LEVEL
      description: "Application log verbosity"
      default: "info"
target_platforms:
  - "Ubuntu 22.04+"
  - "Amazon Linux 2023"
  - "macOS 14+ (development only)"
---
```

**Required manifest fields:**
- `aeos` — Spec version
- `product` — Product name
- `phase` — Which lifecycle phase this document covers
- `required_tools` — Tools that must be available, with version constraints and check commands
- `environment.required` — Environment variables that must be set

**Optional manifest fields:**
- `version` — Product version this document applies to
- `estimated_duration` — Human-readable time estimate
- `risk_level` — Helps agents and humans assess before starting
- `rollback_strategy` — How to undo this phase
- `required_access` — Human-readable access requirements
- `environment.optional` — Optional env vars with defaults
- `target_platforms` — Supported operating systems

### 1.2 Phases

Phases are top-level sections that correspond to lifecycle stages. A single AEOS document typically covers one phase. Multiple documents can be combined for the full lifecycle.

Standard phases (in lifecycle order):

| Phase | Heading Convention |
|-------|--------------------|
| install | `# Install` |
| configure | `# Configure` |
| verify | `# Verify` |
| operate | `# Operate` |
| update | `# Update` |
| troubleshoot | `# Troubleshoot` |
| backup | `# Backup` |
| restore | `# Restore` |
| uninstall | `# Uninstall` |

### 1.3 Steps

Steps are `##`-level headings within a phase. Each step is an **atomic, idempotent unit of work**.

```markdown
## step: <Human-Readable Step Name>
```

The `step:` prefix is required and signals to parsers that this section follows the AEOS step structure.

---

## 2. Step Anatomy

Every step has a fixed set of subsections, all at the `###` heading level. The order is: preconditions → action → verify → on_failure. All sections are required except `on_failure` (though it is strongly recommended).

### 2.1 Preconditions

```markdown
### preconditions
- env: VARIABLE_NAME is set
- env: VARIABLE_NAME matches "pattern"
- run: `command` exits 0
- run: `command` output contains "expected string"
- run: `command` output matches /regex/
- file: /path/to/file exists
- file: /path/to/file contains "string"
- port: 5432 is available
- port: 8080 is not in use
- step: "Previous Step Name" completed
- platform: linux
- platform: darwin
```

**Precondition types:**

| Type | Syntax | Meaning |
|------|--------|---------|
| `env` | `env: VAR is set` | Environment variable exists and is non-empty |
| `env` | `env: VAR matches "pattern"` | Env var matches a glob/regex pattern |
| `run` | `run: \`cmd\` exits 0` | Command exits with code 0 |
| `run` | `run: \`cmd\` output contains "str"` | Command stdout contains the string |
| `run` | `run: \`cmd\` output matches /regex/` | Command stdout matches the regex |
| `file` | `file: /path exists` | File or directory exists |
| `file` | `file: /path contains "str"` | File contents contain the string |
| `port` | `port: N is available` | TCP port N is open/connectable |
| `port` | `port: N is not in use` | TCP port N is not bound |
| `step` | `step: "Name" completed` | A previous step completed successfully |
| `platform` | `platform: linux\|darwin\|windows` | Current OS matches |

**Behavior:** An agent MUST verify all preconditions before executing the action. If any precondition fails, the step is skipped (if optional) or the operation halts with a clear error.

### 2.2 Action

The action section contains the commands to execute. It can be a single code block or multiple blocks with explanatory text between them.

```markdown
### action

```bash
docker compose up -d
```

Wait for services to be ready:

```bash
sleep 10
docker compose ps --format json | jq -e '.[] | select(.State != "running")' && echo "WARN: Not all services running" || echo "All services running"
```
```

**Action conventions:**

- Code blocks MUST specify a language tag (`bash`, `python`, `sql`, etc.)
- Commands run in the working directory specified by the manifest or the previous `cd` command
- Environment variables from the manifest are available
- Text between code blocks is explanatory (for humans). Agents execute code blocks in order.
- If a code block exits non-zero, the step fails and `on_failure` is consulted

### 2.3 Conditional Actions

Decision points use an explicit `if/else` syntax:

```markdown
### action

<!-- if: $DEPLOY_TARGET == "aws" -->
```bash
aws ecs update-service --cluster prod --service gateway --force-new-deployment
```
<!-- elif: $DEPLOY_TARGET == "kubernetes" -->
```bash
helm upgrade cognitionshift ./chart --values values-prod.yaml
```
<!-- elif: $DEPLOY_TARGET == "docker" -->
```bash
docker compose pull && docker compose up -d
```
<!-- else -->
Unsupported deployment target. Set DEPLOY_TARGET to one of: aws, kubernetes, docker.
<!-- endif -->
```

**Conditional syntax:** HTML comments containing `if:`, `elif:`, `else`, `endif` with shell-style variable references and comparisons.

### 2.4 Verify

Verification commands confirm the action succeeded.

```markdown
### verify
- run: `curl -sf http://localhost:8000/health` exits 0
- run: `curl -s http://localhost:8000/health | jq -r .status` output is "healthy"
- run: `docker compose ps --services --filter status=running | wc -l` output is "5"
- port: 8000 is available
- file: /var/log/app/startup.log contains "Ready to accept connections"
```

**Verify conventions:**

- Uses the same syntax as preconditions
- ALL verification checks must pass for the step to be considered successful
- If any check fails, the step is marked failed and `on_failure` is consulted
- Verification should be non-destructive (read-only commands)

### 2.5 On Failure

Error patterns mapped to recovery actions.

```markdown
### on_failure
- pattern: "port already in use"
  recovery: |
    ```bash
    lsof -i :8000 | awk 'NR>1 {print $2}' | xargs kill -9
    ```
  then: retry

- pattern: "connection refused"
  recovery: "Verify the database is running and DATABASE_URL is correct"
  escalate: true

- pattern: "already exists"
  action: continue

- pattern: ".*"
  recovery: "Unexpected error. Check logs: `docker compose logs --tail=50`"
  escalate: true
```

**On_failure fields:**

| Field | Required | Values | Meaning |
|-------|----------|--------|---------|
| `pattern` | Yes | String or regex | Pattern to match against error output |
| `recovery` | Yes | String or code block | Recovery action (code block = executable, string = human instruction) |
| `then` | No | `retry` \| `continue` \| `abort` | What to do after recovery. Default: `abort` |
| `action` | No | `continue` \| `skip` \| `abort` | Shorthand for known-safe patterns (no recovery needed) |
| `escalate` | No | `true` \| `false` | Whether to alert a human. Default: `false` |
| `max_retries` | No | Integer | Max times to retry after recovery. Default: 2 |

**Pattern matching order:** Patterns are evaluated top to bottom. The first match wins. The `".*"` catch-all should be last.

---

## 3. Decision Trees (Troubleshooting)

For troubleshooting phases, AEOS supports **decision trees** — structured diagnostic flows that guide agents through problem resolution.

```markdown
## troubleshoot: Application Returns 502

### symptoms
- HTTP 502 from load balancer
- Application logs show no recent requests

### diagnose

```mermaid
graph TD
    A[502 Error] --> B{Is the app container running?}
    B -->|No| C[Restart: docker compose up -d app]
    B -->|Yes| D{Is the app responding on :8000?}
    D -->|No| E{Check app logs for crash}
    D -->|Yes| F{Is the load balancer config correct?}
    E --> G[Fix based on error, restart]
    F -->|No| H[Reconfigure load balancer]
    F -->|Yes| I[Check network connectivity between LB and app]
```

### diagnostic_steps

1. **Check container status**
   - run: `docker compose ps app`
   - if output contains "Exit": run `docker compose up -d app`, then retry from step 1
   - if output contains "running": continue to step 2

2. **Check application port**
   - run: `curl -sf http://localhost:8000/health`
   - if exits non-zero: run `docker compose logs --tail=100 app`, escalate with logs
   - if exits 0: continue to step 3

3. **Check load balancer connectivity**
   - run: `curl -sf -H "Host: app.example.com" http://localhost:80/health`
   - if exits non-zero: check nginx/ALB configuration
   - if exits 0: the issue may be intermittent — check for resource exhaustion
```

---

## 4. Operational Monitoring Hooks

For the `operate` phase, AEOS supports **monitor** blocks — periodic checks that agents run during normal operations.

```markdown
## monitor: Application Health

### schedule
interval: 5m

### check
- run: `curl -sf http://localhost:8000/health` exits 0
- run: `curl -s http://localhost:8000/health/detailed | jq -r '.data.status'` output is "healthy"

### on_degraded
- pattern: "database.*unhealthy"
  recovery: |
    ```bash
    docker compose restart postgres
    sleep 10
    ```
  then: recheck
  escalate_after: 3 failures

- pattern: "redis.*unhealthy"
  recovery: |
    ```bash
    docker compose restart redis
    sleep 5
    ```
  then: recheck
  escalate_after: 2 failures
```

---

## 5. Update Operations

Updates have special requirements: they must handle data migrations, service restarts with minimal downtime, and rollback if something goes wrong.

```markdown
## step: Apply Database Migration

### preconditions
- run: `docker compose ps postgres` output contains "running"
- run: `pg_isready -d $DATABASE_URL` exits 0
- step: "Create Database Backup" completed

### action
```bash
# Check pending migrations
alembic check 2>&1 || true
# Apply migrations
alembic upgrade head
```

### verify
- run: `alembic check` exits 0
- run: `psql $DATABASE_URL -c "SELECT version_num FROM alembic_version"` output is not empty

### on_failure
- pattern: "Target database is not up to date"
  action: continue
- pattern: "Can't locate revision"
  recovery: |
    ```bash
    alembic stamp head
    ```
  then: retry
  max_retries: 1
- pattern: ".*"
  recovery: |
    Rollback database from backup:
    ```bash
    pg_restore -d $DATABASE_URL -c backup.sql
    ```
  escalate: true

### rollback
```bash
alembic downgrade -1
```
```

The `### rollback` section (optional) provides the inverse operation for update steps. Agents execute rollback steps in reverse order when an update fails partway through.

---

## 6. Conventions

### 6.1 Variable References

Environment variables use `$VARIABLE_NAME` or `${VARIABLE_NAME}` syntax (POSIX shell convention).

### 6.2 Timeouts

Actions and verifications that might hang should specify timeouts:

```markdown
- run: `curl -sf --max-time 15 http://localhost:8000/health` exits 0
```

If no timeout is specified, agents SHOULD apply a reasonable default (60 seconds for commands, 300 seconds for long-running operations).

### 6.3 Idempotency

Every step MUST be idempotent. Running a step twice should produce the same result as running it once. This is the most important constraint in the specification.

**How to achieve idempotency:**
- Use `CREATE IF NOT EXISTS` instead of `CREATE`
- Use `docker compose up -d` (idempotent) instead of `docker run` (creates duplicate containers)
- Check for existing state in preconditions before creating
- Use `--force` or `--replace` flags where appropriate

### 6.4 Secrets

AEOS documents MUST NOT contain secrets, credentials, or API keys. All sensitive values are referenced via environment variables.

```markdown
### preconditions
- env: DATABASE_PASSWORD is set
- env: API_KEY is set
```

### 6.5 Platform-Specific Steps

When steps differ by platform, use conditional actions (Section 2.3) or separate steps with platform preconditions:

```markdown
## step: Install Docker (Linux)

### preconditions
- platform: linux
- run: `docker --version` exits non-zero

### action
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```
```

---

## 7. Parser Guidance

### 7.1 For Agent Implementers

An AEOS-compliant agent:

1. **Parses the manifest** and verifies all required tools and environment variables before starting.
2. **Executes steps in document order** unless step dependencies (`step: "Name" completed`) specify otherwise.
3. **Checks all preconditions** before each step's action.
4. **Executes actions** by running code blocks in order within each step.
5. **Evaluates conditionals** by resolving environment variables and comparing.
6. **Runs all verification checks** after each action.
7. **Consults on_failure** when an action or verification fails, matching patterns top-to-bottom.
8. **Respects escalation** — when `escalate: true`, the agent pauses and alerts a human.
9. **Logs everything** — every command, its output, exit code, and duration.
10. **Never proceeds past a failed verification** unless on_failure explicitly says `action: continue`.

### 7.2 Parsing Rules

- Manifest: YAML between `---` delimiters at document start
- Phase: `#`-level heading
- Step: `##`-level heading starting with `step:`, `monitor:`, or `troubleshoot:`
- Subsections: `###`-level headings (`preconditions`, `action`, `verify`, `on_failure`, `rollback`)
- Code blocks: Fenced with language tag
- Preconditions/Verify: Bullet list with typed prefixes (`env:`, `run:`, `file:`, `port:`, `step:`, `platform:`)
- On_failure: Bullet list with `pattern:`, `recovery:`, `then:`, `action:`, `escalate:`, `max_retries:` fields
- Conditionals: HTML comments with `if:`, `elif:`, `else`, `endif`
- Mermaid diagrams in troubleshooting: informational for humans, agents follow `diagnostic_steps`

---

## 8. Future Considerations

These are not part of v0.1 but are on the roadmap:

- **Dependency graph between steps** — allowing parallel execution of independent steps
- **Approval gates** — steps that require human approval before proceeding (for production deployments)
- **Cost estimation** — estimated cloud resource costs for infrastructure steps
- **Multi-host orchestration** — steps that run on different servers (currently assumed single-host or agent handles SSH)
- **Schema validation** — JSON Schema for the manifest and step structure
- **Test mode** — dry-run execution that validates preconditions and prints planned actions without executing

---

## Appendix A: Complete Step Template

```markdown
## step: <Step Name>

### preconditions
- env: REQUIRED_VAR is set
- run: `prerequisite_check_command` exits 0
- file: /required/path exists

### action

<!-- if: $CONDITION == "value_a" -->
```bash
command_for_value_a
```
<!-- else -->
```bash
command_for_other
```
<!-- endif -->

### verify
- run: `verification_command` exits 0
- run: `verification_command_2` output contains "expected"

### on_failure
- pattern: "known_recoverable_error"
  recovery: |
    ```bash
    recovery_command
    ```
  then: retry
  max_retries: 2

- pattern: "known_safe_error"
  action: continue

- pattern: ".*"
  recovery: "Check logs and investigate"
  escalate: true

### rollback
```bash
undo_command
```
```
