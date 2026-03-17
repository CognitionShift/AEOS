# Getting Started with AEOS

This guide walks you through writing your first AEOS document in 15 minutes. By the end, you'll have an agent-executable install guide for a simple application.

---

## What You're Building

An AEOS document is just a Markdown file with conventions. No special tooling required — any text editor works. The conventions add enough structure that an AI agent can parse and execute the document, while keeping it perfectly readable by humans.

## Prerequisites

You should have:
- A piece of software you want to document operations for
- Familiarity with Markdown
- Basic command-line knowledge

You do **not** need:
- Any special AEOS tools or parsers
- Programming experience beyond shell commands
- An AI agent (you can follow AEOS docs manually too)

---

## Step 1: Create the Manifest

Every AEOS document starts with a YAML front matter block. This tells both humans and agents what to expect before any work begins.

Create a file called `install.md` and start with:

```yaml
---
aeos: "0.1"
product: "My Application"
version: "1.0.0"
phase: install
estimated_duration: "10m"
risk_level: low
rollback_strategy: "docker compose down -v"
required_tools:
  - name: docker
    version: ">=24.0"
    check: "docker --version"
  - name: curl
    check: "curl --version"
environment:
  required:
    - name: APP_SECRET
      description: "Application secret key"
      example: "$(openssl rand -hex 32)"
  optional:
    - name: APP_PORT
      description: "Port to run the application on"
      default: "8080"
target_platforms:
  - "Ubuntu 22.04+"
  - "macOS 14+"
---
```

**Key points:**
- `required_tools` includes a `check` command. An agent runs this to verify the tool exists before starting. A human glances at the list.
- `environment.required` lists what must be set. No surprises halfway through the install.
- `estimated_duration` sets expectations. Agents can use this for timeout planning.

## Step 2: Write Your First Step

After the front matter, add a phase heading and your first step:

```markdown
# Install

## step: Pull and Start Application

### preconditions
- run: `docker --version` exits 0
- env: APP_SECRET is set
- port: 8080 is not in use

### action

```bash
docker run -d \
  --name myapp \
  -p ${APP_PORT:-8080}:8080 \
  -e APP_SECRET=${APP_SECRET} \
  myorg/myapp:latest
```

### verify
- run: `docker ps --filter name=myapp --format '{{.Status}}'` output contains "Up"
- run: `curl -sf http://localhost:${APP_PORT:-8080}/health` exits 0

### on_failure
- pattern: "port is already allocated"
  recovery: |
    ```bash
    docker stop myapp 2>/dev/null; docker rm myapp 2>/dev/null
    ```
  then: retry

- pattern: "Cannot connect to the Docker daemon"
  recovery: "Docker is not running. Start it with: `sudo systemctl start docker`"
  escalate: true

- pattern: ".*"
  recovery: "Check Docker logs: `docker logs myapp`"
  escalate: true
```

That's a complete AEOS step. Let's break down what makes it work:

### Preconditions — The Gate

```markdown
### preconditions
- run: `docker --version` exits 0
- env: APP_SECRET is set
- port: 8080 is not in use
```

An agent checks every precondition **before** running the action. If any fails, it stops and tells you why — not three steps later when something explodes.

A human scanning this section immediately knows what they need before starting.

### Action — The Work

```markdown
### action

```bash
docker run -d --name myapp ...
```
```

The actual commands. Code blocks with language tags. Simple.

**Important:** Actions should be **idempotent**. If someone runs this step twice, it shouldn't create a mess. That's why the `on_failure` section handles "port is already allocated" by cleaning up and retrying.

### Verify — The Proof

```markdown
### verify
- run: `docker ps --filter name=myapp --format '{{.Status}}'` output contains "Up"
- run: `curl -sf http://localhost:8080/health` exits 0
```

Not "you should see the app running." A specific command with a specific expected result. No ambiguity.

### On Failure — The Safety Net

```markdown
### on_failure
- pattern: "port is already allocated"
  recovery: ...
  then: retry
```

Each failure pattern maps to a specific recovery action. The `then` field tells the agent what to do after recovery:
- `retry` — Run the action again
- `continue` — Skip this step (the error was harmless)
- `abort` — Stop everything (default)

The `escalate: true` flag means "this needs a human." Agents pause and notify.

## Step 3: Add More Steps

Real installs have multiple steps. Each step follows the same structure:

```markdown
## step: Run Database Migration

### preconditions
- step: "Pull and Start Application" completed
- run: `curl -sf http://localhost:8080/health` exits 0

### action

```bash
docker exec myapp python manage.py migrate
```

### verify
- run: `docker exec myapp python manage.py showmigrations | grep -c '\[X\]'` output is >= 1

### on_failure
- pattern: "already applied"
  action: continue
- pattern: ".*"
  recovery: "Migration failed. Check: `docker exec myapp python manage.py showmigrations`"
  escalate: true
```

Notice `step: "Pull and Start Application" completed` in the preconditions. This creates a dependency chain — the agent knows it can't run this step until the previous one succeeds.

## Step 4: Add a Final Verification Step

End your install doc with a comprehensive health check:

```markdown
## step: Verify Installation

### preconditions
- step: "Run Database Migration" completed

### action

```bash
echo "=== Installation Complete ==="
echo "Health: $(curl -s http://localhost:${APP_PORT:-8080}/health)"
echo "URL: http://localhost:${APP_PORT:-8080}"
echo ""
echo "Next: See configure.md for post-install configuration."
```

### verify
- run: `curl -sf http://localhost:${APP_PORT:-8080}/health` exits 0
- run: `docker ps --filter name=myapp --filter status=running | wc -l` output is >= 2
```

---

## The Complete Document

Here's your full `install.md`:

```markdown
---
aeos: "0.1"
product: "My Application"
version: "1.0.0"
phase: install
estimated_duration: "10m"
risk_level: low
rollback_strategy: "docker compose down -v"
required_tools:
  - name: docker
    version: ">=24.0"
    check: "docker --version"
  - name: curl
    check: "curl --version"
environment:
  required:
    - name: APP_SECRET
      description: "Application secret key"
      example: "$(openssl rand -hex 32)"
  optional:
    - name: APP_PORT
      description: "Port to run the application on"
      default: "8080"
target_platforms:
  - "Ubuntu 22.04+"
  - "macOS 14+"
---

# Install

## step: Pull and Start Application

### preconditions
- run: `docker --version` exits 0
- env: APP_SECRET is set
- port: 8080 is not in use

### action

\```bash
docker run -d \
  --name myapp \
  -p ${APP_PORT:-8080}:8080 \
  -e APP_SECRET=${APP_SECRET} \
  myorg/myapp:latest
\```

### verify
- run: `docker ps --filter name=myapp --format '{{.Status}}'` output contains "Up"
- run: `curl -sf http://localhost:${APP_PORT:-8080}/health` exits 0

### on_failure
- pattern: "port is already allocated"
  recovery: |
    \```bash
    docker stop myapp 2>/dev/null; docker rm myapp 2>/dev/null
    \```
  then: retry

- pattern: "Cannot connect to the Docker daemon"
  recovery: "Start Docker: `sudo systemctl start docker`"
  escalate: true

- pattern: ".*"
  recovery: "Check logs: `docker logs myapp`"
  escalate: true


## step: Run Database Migration

### preconditions
- step: "Pull and Start Application" completed
- run: `curl -sf http://localhost:${APP_PORT:-8080}/health` exits 0

### action

\```bash
docker exec myapp python manage.py migrate
\```

### verify
- run: `docker exec myapp python manage.py showmigrations | grep -c '\[X\]'` output is >= 1

### on_failure
- pattern: "already applied"
  action: continue
- pattern: ".*"
  recovery: "Migration failed. Check: `docker exec myapp python manage.py showmigrations`"
  escalate: true


## step: Verify Installation

### preconditions
- step: "Run Database Migration" completed

### action

\```bash
echo "=== Installation Complete ==="
echo "Health: $(curl -s http://localhost:${APP_PORT:-8080}/health)"
echo "URL: http://localhost:${APP_PORT:-8080}"
\```

### verify
- run: `curl -sf http://localhost:${APP_PORT:-8080}/health` exits 0
```

That's it. A human can follow this step by step. An AI agent can parse the structure, check preconditions, execute actions, verify results, and recover from errors — all without guessing.

---

## What's Next

- **[Writing Guide](writing-guide.md)** — Best practices, common patterns, and mistakes to avoid when writing AEOS documents
- **[Agent Implementation Guide](agent-guide.md)** — How to build an agent that executes AEOS documents
- **[Full Specification](../spec/SPECIFICATION.md)** — Complete reference for all AEOS constructs
- **[Examples](../examples/)** — Real-world AEOS documents for production software
