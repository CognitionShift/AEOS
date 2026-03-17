# AEOS Agent Implementation Guide

How to build an AI agent (or integrate into an existing one) that executes AEOS documents. This guide covers parsing, execution, state management, and edge cases.

---

## Overview

An AEOS-compliant agent does four things:

1. **Parse** — Read an AEOS Markdown document and extract the manifest, steps, and their subsections into a structured representation.
2. **Plan** — Validate the manifest (tools, env vars, platform), build the step dependency graph, and present a summary before execution.
3. **Execute** — Run steps in order: check preconditions → run action → verify → handle failures.
4. **Report** — Log every command, its output, exit code, and duration. Produce a summary at the end.

---

## 1. Parsing

### Document Structure

An AEOS document is Markdown with conventions. You don't need a custom parser — a Markdown parser plus some pattern matching handles it.

```
Document
├── Manifest (YAML front matter)
├── Phase heading (# Install)
└── Steps (## step: Name)
    ├── preconditions (### preconditions)
    ├── action (### action)
    │   ├── Code blocks (```bash ... ```)
    │   ├── Prose (ignored during execution)
    │   └── Conditionals (<!-- if: ... -->)
    ├── verify (### verify)
    ├── on_failure (### on_failure)
    └── rollback (### rollback) [optional]
```

### Parsing Algorithm

```
1. Extract YAML front matter between first --- delimiters
2. Split remaining content by ## headings
3. For each ## heading starting with "step:", "monitor:", or "troubleshoot:":
   a. Extract name from heading text after the prefix
   b. Split content by ### headings
   c. For each ### section:
      - "preconditions" → parse as typed bullet list
      - "action" → extract code blocks and conditionals
      - "verify" → parse as typed bullet list (same format as preconditions)
      - "on_failure" → parse as structured failure handlers
      - "rollback" → extract code blocks
```

### Precondition/Verify Parsing

Each bullet starts with a type prefix:

```
- env: VAR_NAME is set          → type=env, var=VAR_NAME, check=is_set
- env: VAR_NAME matches "pat"   → type=env, var=VAR_NAME, check=matches, pattern="pat"
- run: `cmd` exits 0            → type=run, command="cmd", expect=exit_code, value=0
- run: `cmd` output contains "x"→ type=run, command="cmd", expect=contains, value="x"
- run: `cmd` output is "x"      → type=run, command="cmd", expect=equals, value="x"
- run: `cmd` output is >= N     → type=run, command="cmd", expect=gte, value=N
- run: `cmd` output matches /x/ → type=run, command="cmd", expect=regex, value="x"
- file: /path exists             → type=file, path="/path", check=exists
- file: /path contains "x"      → type=file, path="/path", check=contains, value="x"
- port: N is available           → type=port, port=N, check=available (connectable)
- port: N is not in use          → type=port, port=N, check=not_in_use (not bound)
- step: "Name" completed         → type=step, name="Name", check=completed
- platform: linux                → type=platform, value="linux"
```

### Conditional Parsing

Conditionals are HTML comments wrapping code blocks:

```
<!-- if: $VAR == "value" -->     → condition type=equals, var=VAR, value="value"
<!-- elif: $VAR == "other" -->   → alternate condition
<!-- else -->                    → default branch
<!-- endif -->                   → end conditional
```

Parse the condition expression as: `$VARIABLE OPERATOR "VALUE"` where operator is `==`, `!=`, `contains`, `matches`.

### On_failure Parsing

Each bullet in on_failure is a structured handler:

```
- pattern: "regex or string"
  recovery: "text or code block"
  then: retry | continue | abort
  action: continue | skip | abort        # shorthand (no recovery needed)
  escalate: true | false
  max_retries: N
```

Fields after `pattern:` are indented key-value pairs. `recovery:` can be a single-line string or a multi-line block (indicated by `|`).

---

## 2. Planning (Pre-Execution)

Before executing any steps, the agent should:

### 2.1 Validate Manifest

```python
def validate_manifest(manifest):
    errors = []
    
    # Check required tools
    for tool in manifest.get("required_tools", []):
        exit_code = run(tool["check"]).exit_code
        if exit_code != 0:
            errors.append(f"Required tool missing: {tool['name']} (check: {tool['check']})")
        if "version" in tool:
            # Parse version constraint and verify
            actual_version = parse_version(run(tool["check"]).stdout)
            if not meets_constraint(actual_version, tool["version"]):
                errors.append(f"{tool['name']} version {actual_version} does not meet {tool['version']}")
    
    # Check required environment variables
    for env_var in manifest.get("environment", {}).get("required", []):
        if not os.environ.get(env_var["name"]):
            errors.append(f"Required environment variable not set: {env_var['name']}")
    
    # Check platform
    for platform in manifest.get("target_platforms", []):
        # Informational — warn if current platform not in list
        pass
    
    if errors:
        report_errors(errors)
        return False
    return True
```

### 2.2 Present Execution Plan

Before running anything, show the user what will happen:

```
AEOS Execution Plan
────────────────────────────────────────
Product:   CognitionShift Enterprise AI Gateway v0.1.0
Phase:     install
Duration:  ~30m
Risk:      low
Rollback:  docker compose down -v

Steps:
  1. Verify System Requirements
  2. Install Docker
  3. Clone Repository
  4. Generate Environment Configuration
  5. Pull Docker Images
  6. Start Infrastructure Services
  7. Run Database Migrations
  8. Start Application Services
  9. Create Admin Account
  10. Verify Model Provider Connectivity
  11. Final Verification

Proceed? [Y/n]
```

For automated execution (no human in the loop), skip the confirmation but log the plan.

---

## 3. Execution

### 3.1 Step Execution Loop

```python
async def execute_document(document):
    manifest = document.manifest
    
    if not validate_manifest(manifest):
        return ExecutionResult(success=False, reason="Manifest validation failed")
    
    completed_steps = set()
    results = []
    
    for step in document.steps:
        result = await execute_step(step, completed_steps)
        results.append(result)
        
        if result.success:
            completed_steps.add(step.name)
        elif result.action == "continue":
            completed_steps.add(step.name)  # Marked complete despite "failure"
        elif result.action == "abort":
            # Optionally run rollbacks in reverse order
            if manifest.get("rollback_strategy"):
                await execute_rollbacks(results)
            return ExecutionResult(success=False, failed_step=step.name, results=results)
    
    return ExecutionResult(success=True, results=results)
```

### 3.2 Precondition Checking

```python
async def check_preconditions(step, completed_steps):
    for pre in step.preconditions:
        result = await evaluate_check(pre)
        if not result.passed:
            return CheckResult(
                passed=False,
                failed_check=pre,
                message=f"Precondition failed: {pre.raw_text}\nGot: {result.actual}",
            )
    return CheckResult(passed=True)
```

### 3.3 Action Execution

```python
async def execute_action(step):
    for block in step.action_blocks:
        if block.type == "conditional":
            # Evaluate condition
            branch = evaluate_conditional(block)
            if branch:
                result = await run_code_block(branch)
                if result.exit_code != 0:
                    return ActionResult(success=False, output=result.stderr, exit_code=result.exit_code)
        elif block.type == "code":
            result = await run_code_block(block)
            if result.exit_code != 0:
                return ActionResult(success=False, output=result.stderr, exit_code=result.exit_code)
        # block.type == "text" → skip (prose for humans)
    
    return ActionResult(success=True)
```

### 3.4 Failure Handling

```python
async def handle_failure(step, error_output):
    for handler in step.on_failure:
        if re.search(handler.pattern, error_output, re.IGNORECASE):
            # Matched a failure pattern
            
            if handler.action == "continue":
                return FailureResult(action="continue")
            
            if handler.action == "skip":
                return FailureResult(action="skip")
            
            if handler.escalate:
                notify_human(step.name, error_output, handler.recovery)
                return FailureResult(action="abort", escalated=True)
            
            if handler.recovery:
                # Execute recovery commands
                if is_code_block(handler.recovery):
                    await run_code_block(handler.recovery)
                else:
                    # Plain text recovery — log for human reference
                    log(f"Recovery guidance: {handler.recovery}")
                
                if handler.then == "retry":
                    return FailureResult(action="retry", max_retries=handler.max_retries or 2)
                elif handler.then == "continue":
                    return FailureResult(action="continue")
            
            return FailureResult(action="abort")
    
    # No pattern matched — default to abort
    return FailureResult(action="abort", message="Unhandled error — no matching failure pattern")
```

### 3.5 Retry Logic

```python
async def execute_step(step, completed_steps, attempt=1, max_attempts=3):
    # 1. Check preconditions
    pre_check = await check_preconditions(step, completed_steps)
    if not pre_check.passed:
        return StepResult(success=False, reason=f"Precondition failed: {pre_check.message}")
    
    # 2. Execute action
    action_result = await execute_action(step)
    
    if not action_result.success:
        # 3. Handle failure
        failure = await handle_failure(step, action_result.output)
        
        if failure.action == "retry" and attempt < max_attempts:
            return await execute_step(step, completed_steps, attempt + 1, 
                                       min(max_attempts, failure.max_retries + 1))
        elif failure.action == "continue":
            return StepResult(success=True, note="Continued after handled failure")
        else:
            return StepResult(success=False, reason=action_result.output, escalated=failure.escalated)
    
    # 4. Verify
    verify_result = await check_preconditions_as_verify(step.verify_checks)
    if not verify_result.passed:
        # Verification failed — try failure handlers
        failure = await handle_failure(step, f"Verification failed: {verify_result.message}")
        if failure.action == "retry" and attempt < max_attempts:
            return await execute_step(step, completed_steps, attempt + 1)
        return StepResult(success=False, reason=f"Verification failed: {verify_result.message}")
    
    return StepResult(success=True)
```

---

## 4. Monitor Execution

For `operate` phase documents with `monitor:` blocks:

```python
async def run_monitors(document):
    for monitor in document.monitors:
        interval = parse_duration(monitor.schedule.interval)
        
        consecutive_failures = 0
        
        while True:
            await asyncio.sleep(interval.total_seconds())
            
            all_passed = True
            for check in monitor.checks:
                result = await evaluate_check(check)
                if not result.passed:
                    all_passed = False
                    break
            
            if all_passed:
                consecutive_failures = 0
                continue
            
            # Degraded — find matching handler
            consecutive_failures += 1
            
            for handler in monitor.on_degraded:
                if re.search(handler.pattern, result.output, re.IGNORECASE):
                    if handler.recovery:
                        await run_code_block(handler.recovery)
                    
                    if handler.then == "recheck":
                        # Run checks again after recovery
                        recheck_passed = await run_all_checks(monitor.checks)
                        if recheck_passed:
                            consecutive_failures = 0
                    
                    if handler.escalate_after and consecutive_failures >= handler.escalate_after:
                        notify_human(monitor.name, result.output)
                    
                    break
```

---

## 5. Logging

Every agent execution should produce a structured log. This is essential for debugging and audit:

```json
{
  "execution_id": "uuid",
  "document": "install.md",
  "product": "CognitionShift Enterprise AI Gateway",
  "phase": "install",
  "started_at": "2026-03-17T10:00:00Z",
  "completed_at": "2026-03-17T10:28:42Z",
  "success": true,
  "steps": [
    {
      "name": "Verify System Requirements",
      "started_at": "2026-03-17T10:00:01Z",
      "duration_ms": 1200,
      "preconditions": {"passed": true, "checks": 3},
      "action": {
        "commands_run": 1,
        "exit_codes": [0]
      },
      "verify": {"passed": true, "checks": 2},
      "result": "success"
    },
    {
      "name": "Install Docker",
      "started_at": "2026-03-17T10:00:02Z",
      "duration_ms": 45000,
      "preconditions": {"passed": true, "checks": 2, "notes": "Docker already installed, skipped action"},
      "action": {"skipped": true, "reason": "conditional evaluated to skip"},
      "verify": {"passed": true, "checks": 3},
      "result": "success"
    }
  ]
}
```

### What to Log

For every command executed:
- The command itself (with env vars expanded)
- stdout (truncated to reasonable length)
- stderr
- Exit code
- Duration in milliseconds
- Which step and section it belongs to

### What NOT to Log

- Values of secret environment variables (log the variable name, not the value)
- Full file contents (log file paths and sizes)
- Credentials from command output (redact known patterns)

---

## 6. Edge Cases

### Conditional With Missing Variable

If a conditional references an unset variable (`$UNSET_VAR`), treat it as empty string. `$UNSET_VAR == "production"` evaluates to false. Don't crash.

### Precondition `run:` Command Hangs

Apply a default timeout (60 seconds) to all `run:` checks. If the command includes an explicit timeout (`--max-time`, `--timeout`), respect that instead.

### Step Dependency Not Found

If a precondition says `step: "Nonexistent Step" completed` and that step doesn't exist in the document, fail the precondition with a clear error message pointing to the missing step name.

### Multiple Code Blocks in Action

Execute all code blocks in order within a single shell context if possible (so `cd` in one block affects the next). If your agent runs each block in a separate shell, insert a note in the execution log.

### Empty on_failure Section

If a step has no `on_failure` section and the action fails, the default behavior is abort with the error output. Document this in your agent's output.

### Platform Precondition Mismatch

If a step has `platform: linux` and you're on macOS, skip the step silently (it's not an error — it's a platform-specific step that doesn't apply). Log that it was skipped and why.

---

## 7. Agent UX Recommendations

### Show Progress

During execution, show which step is running, how many remain, and elapsed time:

```
[3/11] Clone Repository... ✓ (2.1s)
[4/11] Generate Environment Configuration... ✓ (0.3s)
[5/11] Pull Docker Images... ⟳ (pulling 3 images...)
```

### Show Failures Clearly

When a step fails, show:
1. Which step failed
2. The error output
3. Which on_failure pattern matched (if any)
4. What recovery action was taken
5. Whether a human needs to intervene

```
[6/11] Start Infrastructure Services... ✗
  Error: "connection refused" on PostgreSQL health check
  Matched: pattern "connection refused"
  Recovery: Restarting postgres container...
  Retry: attempt 2 of 3
[6/11] Start Infrastructure Services... ✓ (retry succeeded)
```

### Summarize at the End

```
AEOS Execution Complete
───────────────────────
Product:  CognitionShift Enterprise AI Gateway
Phase:    install
Duration: 28m 42s
Result:   SUCCESS (11/11 steps passed)

Steps:
  ✓ Verify System Requirements (1.2s)
  ✓ Install Docker (skipped — already installed)
  ✓ Clone Repository (2.1s)
  ✓ Generate Environment Configuration (0.3s)
  ✓ Pull Docker Images (3m 12s)
  ✓ Start Infrastructure Services (18s, 1 retry)
  ✓ Run Database Migrations (4.2s)
  ✓ Start Application Services (15.1s)
  ✓ Create Admin Account (0.8s)
  ✓ Verify Model Provider Connectivity (2.3s)
  ✓ Final Verification (1.1s)

Access: https://localhost
```

---

## 8. Testing Your Agent

### Test Documents

Create minimal AEOS documents that exercise specific features:

| Test | What It Validates |
|------|-------------------|
| `test-happy-path.md` | All steps pass, no failures |
| `test-precondition-fail.md` | A precondition fails — agent should stop cleanly |
| `test-retry.md` | Action fails, recovery + retry succeeds |
| `test-escalation.md` | Action fails, agent escalates to human |
| `test-conditional.md` | Conditional branches execute correctly |
| `test-idempotent.md` | Run the same document twice — second run should be all `continue` or skips |
| `test-monitor.md` | Monitor block fires on interval and recovers from degraded state |

### Compliance Checklist

An AEOS-compliant agent:

- [ ] Parses YAML manifest from front matter
- [ ] Validates all required tools before execution
- [ ] Validates all required environment variables before execution
- [ ] Executes steps in document order
- [ ] Respects `step:` dependencies in preconditions
- [ ] Evaluates all precondition types (`env`, `run`, `file`, `port`, `step`, `platform`)
- [ ] Executes code blocks in order within actions
- [ ] Evaluates conditional blocks (`if/elif/else/endif`)
- [ ] Runs all verification checks after each action
- [ ] Matches failure patterns top-to-bottom
- [ ] Executes recovery code blocks
- [ ] Respects `then: retry` with `max_retries` limit
- [ ] Respects `action: continue` for safe errors
- [ ] Pauses and notifies human on `escalate: true`
- [ ] Applies default timeouts to commands
- [ ] Logs all commands, outputs, exit codes, and durations
- [ ] Never logs secret values
- [ ] Produces a structured execution summary
- [ ] Handles graceful shutdown mid-execution
