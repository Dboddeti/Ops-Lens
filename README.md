# OpsLens — Incident-to-Recovery Engineering Simulator

**Detect. Gather evidence. Recover safely. Verify. Document.**

OpsLens is a **local, Python standard-library SRE portfolio project** that demonstrates a guarded incident-to-recovery workflow using **synthetic** application-health data. Its purpose is to practice operational judgment: a restart does not prove that a service recovered, and a recent deployment does not prove root cause.

> **Scope and safety:** This is a simulator—not a production AWS platform. It makes **no AWS API calls, no real HTTP health checks, and no infrastructure changes**. All incident data, approval decisions, recovery actions, and outcomes are simulated. AWS integration is future work, subject to a separately approved cost and security plan.

## What is implemented

- Seven deterministic, configurable incident scenarios (HTTP 200/500/502/503).
- Synthetic evidence collection and a 15-minute change-correlation window; **causation remains unconfirmed**.
- Guardrails for simulated approval, diagnostic evidence, and an action allowlist.
- Simulated recovery with explicit post-action verification or escalation.
- Versioned JSON incident reports, archived reports, and an append-only local JSONL audit timeline.
- Fourteen automated unit tests covering success, denial, failure, malformed inputs, correlation, and report creation.

## Architecture

```text
Synthetic scenarios (configs/scenarios.json)
                |
                v
  Validate -> Detect -> Evidence -> Correlate changes
                |
                v
   Guardrails (approval + allowlist + evidence)
                |
                v
    Simulated recovery / block / no action
                |
                v
        Verify simulated health status
                |
                v
    JSON report + archived report + audit log
```

See [architecture](docs/architecture.md), [decision log](docs/decision-log.md), and [test plan](docs/test-plan.md).

For a screen-recorded portfolio walkthrough, see the [60-second demo guide](docs/demo.md).

## Quick start

From the **repository root**, with Python 3.11+ installed:

```powershell
# Optional isolated environment on Windows PowerShell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1

# No pip install needed: standard library only
python -m app.opslens --list-scenarios
python -m app.opslens --scenario http-500-after-deploy
python -m unittest discover -s tests -v
```

For macOS/Linux, activate the environment using `source .venv/bin/activate`. See [Windows setup](docs/windows-setup.md) for troubleshooting.

### Reproduce safe and failed outcomes

```powershell
python -m app.opslens --scenario approval-denied
python -m app.opslens --scenario failed-verification
python -m app.opslens --scenario missing-evidence
```

| Scenario | Simulated outcome |
| --- | --- |
| `http-500-after-deploy` | 500 → 200; recovery verified; nearby change **not** proven causal |
| `approval-denied` | Recovery blocked |
| `failed-verification` | Recovery attempted; final 500; escalation recommended |
| `missing-evidence` | Recovery blocked |
| `unapproved-action` | Recovery blocked by allowlist |
| `healthy-service` | No recovery needed |
| `unrelated-change` | Recovery verified; older deployment not correlated |

## Output

After a run, inspect `reports/incident-report.json`, `reports/archive/`, and `logs/audit.jsonl`. Generated reports and audit logs are intentionally excluded from Git by `.gitignore`.

## Tests and evidence

Run `python -m unittest discover -s tests -v`. The author reported **14 passing tests and seven exercised scenarios on Windows 11** during the local milestone. This is user-reported verification, **not a hosted CI run**. Re-run the command on your own machine to reproduce the checks.

## Project boundaries and roadmap

**Not implemented:** AWS CloudWatch, Lambda, EventBridge, Systems Manager, real service monitoring, production approvals, actual restarts, dashboards, distributed tracing, rollback, and automated root-cause determination.

**Next:** Improve test automation and demonstration materials; then review least-privilege security and likely charges before considering any optional AWS integration.

This project is a learning and portfolio demonstration, not an operational production incident system.
