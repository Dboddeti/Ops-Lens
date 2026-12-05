# OpsLens — reproducible 60-second demo

This is a **local synthetic simulation**, not live AWS monitoring or an actual infrastructure restart.

## Recording storyboard

1. **0–10 sec — The problem:** Explain why a completed restart is not evidence of recovery.
2. **10–25 sec — Verified recovery:** Run the success scenario. Show synthetic HTTP 500, three evidence items, and verified simulated HTTP 200.
3. **25–40 sec — Failed recovery:** Run the failed-verification scenario. Show the final HTTP 500, `Recovered: False` and escalation recommendation.
4. **40–50 sec — Evidence:** Open the JSON incident report, highlighting the timeline, guardrail decisions and unconfirmed change causation.
5. **50–60 sec — Tests:** Run the test suite and display the 14 passing tests only if they pass on camera.

## Commands (PowerShell, from the repository root)

```powershell
python -m app.opslens --scenario http-500-after-deploy
python -m app.opslens --scenario failed-verification
Get-Content .\reports\incident-report.json
python -m unittest discover -s tests -v
```

The latest report is overwritten after each run. Archived synthetic reports are stored under `reports/archive/`; local audit entries are appended to `logs/audit.jsonl`. These files are ignored by Git.

## Talking points

- Missing evidence should block automated recovery.
- A deployment three minutes before an incident is a temporal association, **not proven causation**.
- Recovery verification must be independent of the attempted action.
- Production readiness would require real telemetry, authenticated approvals, least-privilege IAM, rollback planning, cost controls and explicit approval before AWS provisioning.

**Screen recording safety:** Show synthetic output only. Hide all tokens, private files and personal information. Never describe this demo as a production AWS deployment.
