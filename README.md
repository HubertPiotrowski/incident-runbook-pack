# Incident Runbook Pack (ECS/ALB/RDS) — v0.1

Pragmatic, copy‑paste friendly runbooks for common production incidents in small teams using AWS.

TL;DR
- Triage fast with known signals, queries, and CLI commands
- Roll back in minutes when needed; document the fix right after
- Keep ops boring (in a good way)

What’s inside
- runbooks/alb-5xx-triage.md — ALB 5xx spikes triage
- runbooks/ecs-oom-crashloop-triage.md — ECS task OOM/CrashLoop/CPU throttle triage
- runbooks/rds-connection-errors.md — RDS connection/timeout/auth issues
- queries/ — CloudWatch Logs Insights queries (generic patterns)
- cli/aws-cli-snippets.md — Ready-to-run AWS CLI commands

Who is this for
- Small teams (2–20 engineers) who want reliable, low‑maintenance operations
- Junior/Support→DevOps engineers needing clear, battle-tested steps

Quickstart (15–20 minutes)
1) Browse the runbooks/ folder and pick the scenario that matches your incident
2) Copy the Queries and CLI commands into your console (adjust log group names/regions)
3) If a rollback is needed, follow the 5‑step rollback in each runbook
4) After resolution, add a short “Fix” note to your repo’s README/Runbook and open an issue to automate a guardrail

Requirements
- AWS account access and AWS CLI configured (aws configure)
- CloudWatch Logs enabled for ECS tasks; ALB metrics in CloudWatch
- Optional: GitHub Actions if you want to wire the rollback workflow

Rollback in 5 minutes (pattern)
- Identify last known good image tag (e.g., from previous successful deployment)
- Scale service to desired count = 0 → update task definition with known-good image → scale back
- Confirm healthy targets in ALB target group; watch error-rate/latency graphs
- Post-incident: document root cause; add regression check (pipeline/test/alert)

Repo structure
- runbooks/
  - alb-5xx-triage.md
  - ecs-oom-crashloop-triage.md
  - rds-connection-errors.md
- queries/
  - cw-insights-alb-5xx.txt
  - cw-insights-ecs-errors.txt
- cli/
  - aws-cli-snippets.md

Notes
- Keep secrets out of docs. Use parameter store/secrets manager and redacted logs
- Contributions welcome: open an issue with context and logs (redacted)

