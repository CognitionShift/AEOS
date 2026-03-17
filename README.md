# Agent-Executable Operations Specification (AEOS)

**Version:** 0.1.0-draft
**Status:** Draft
**Authors:** Eric Whyne, Data Machines / CognitionShift
**License:** Apache 2.0

---

## What Is This?

AEOS is a documentation format for software installation, configuration, and operations that is **both human-readable and reliably executable by AI agents**.

Traditional software documentation exists in an awkward middle ground: too ambiguous for machines (prose with implied context, judgment calls embedded in paragraphs) and too tedious for humans (step 47 of 90, copy this exact YAML block). AI agents reading traditional docs must interpret intent, guess at edge cases, and hope the author's mental model matches reality.

AEOS solves this by defining a lightweight set of Markdown conventions that preserve human readability while adding the structure an AI agent needs to execute operations **deterministically** — with explicit preconditions, verification commands, error recovery paths, and decision trees.

## Why?

Three trends are converging:

1. **AI agents are increasingly handling software operations.** IT teams already use AI assistants for deployment, configuration, and troubleshooting. This will accelerate.

2. **Enterprise software is getting harder to deploy, not easier.** Kubernetes, microservices, multi-cloud — the operational complexity of modern software requires expertise that's expensive and scarce.

3. **Nobody has standardized how to write docs that agents can reliably execute.** Ansible and Terraform solve infrastructure-as-code, but the gap between "here's our install guide" and "here's a fully automated deployment" remains a manual translation step.

AEOS closes that gap. Software vendors write their operational docs in AEOS format once, and any AI agent — regardless of vendor or model — can execute them reliably.

## Design Principles

1. **Human-first, machine-friendly.** AEOS documents are Markdown. A human can read them, understand them, and follow them manually. The structured conventions are natural enough that they improve the human experience too.

2. **Idempotent by default.** Every step can be re-run safely. An agent that crashes mid-operation can restart from any step without corruption.

3. **Verify everything.** No step proceeds without explicit verification that preconditions are met and the action succeeded. "Trust but verify" is not good enough — just verify.

4. **Fail explicitly.** Every step includes failure patterns and recovery paths. An agent should never encounter an error it doesn't have guidance for.

5. **Declarative decisions.** Decision points are explicit conditionals, not prose. "If you're on AWS, you might want to consider..." becomes a deterministic branch.

6. **Full lifecycle.** AEOS covers the complete operational lifecycle: install → configure → verify → monitor → update → troubleshoot → backup → restore → uninstall.

## Quick Example

```markdown
## step: Configure Database Connection

### preconditions
- env: DATABASE_URL is set
- run: `pg_isready -d $DATABASE_URL` exits 0
- file: ./alembic.ini exists

### action
\```bash
alembic upgrade head
\```

### verify
- run: `psql $DATABASE_URL -c "SELECT count(*) FROM alembic_version"` returns 1 row
- run: `psql $DATABASE_URL -c "SELECT version_num FROM alembic_version"` output is not empty

### on_failure
- pattern: "database .* does not exist"
  recovery: `createdb $(echo $DATABASE_URL | grep -oP '(?<=/)[^?]+$')`
  then: retry
- pattern: "connection refused"
  recovery: Check that PostgreSQL is running and DATABASE_URL is correct
  escalate: true
- pattern: "already at head"
  action: continue
```

## Documentation

| Document | Audience | Description |
|----------|----------|-------------|
| **[Getting Started](docs/getting-started.md)** | Authors (new) | Write your first AEOS document in 15 minutes |
| **[Writing Guide](docs/writing-guide.md)** | Authors | Best practices, patterns, anti-patterns, and a pre-publish checklist |
| **[Agent Implementation Guide](docs/agent-guide.md)** | Developers | Build an agent that parses and executes AEOS documents — parsing, execution loop, failure handling, logging |
| **[Specification](spec/SPECIFICATION.md)** | Reference | Complete specification — manifests, step anatomy, conditionals, monitors, decision trees, parser rules |

## Operations Lifecycle

AEOS documents are organized by operational phase:

| Phase | Purpose | Example |
|-------|---------|---------|
| **install** | First-time deployment | Install dependencies, create database, deploy containers |
| **configure** | Post-install configuration | Set environment variables, configure SSO, set up models |
| **verify** | Validate deployment health | Run smoke tests, check all services, verify connectivity |
| **operate** | Ongoing operations | Monitor health, manage users, rotate credentials |
| **update** | Software updates | Apply patches, run migrations, update containers |
| **troubleshoot** | Diagnose and fix issues | Decision trees for common problems |
| **backup** | Data protection | Database dumps, file backups, configuration export |
| **restore** | Disaster recovery | Restore from backup, rebuild from scratch |
| **uninstall** | Clean removal | Remove all components, clean up data |

## Reference Implementation

See **[examples/cognitionshift-gateway/](examples/cognitionshift-gateway/)** for a complete AEOS-format operations guide for the CognitionShift Enterprise AI Gateway.

## Contributing

This specification is in early draft. We welcome feedback, use cases, and contributions.

- Open an issue for questions or suggestions
- PRs welcome for spec improvements and additional examples

## License

Apache 2.0 — use it freely in commercial and open-source projects.
