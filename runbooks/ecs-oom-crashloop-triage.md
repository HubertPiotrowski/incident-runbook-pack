# ECS OOM/CrashLoop/CPU Throttle — Triage Runbook

Signals
- Tasks stopping with OOMKilled / ExitCode != 0
- High CPU throttle or memory usage, restart loops

Immediate checks (2–5 min)
1) aws ecs describe-services: desired vs running count; recent deployments
2) aws ecs describe-tasks: lastStatus, stoppedReason, exitCode
3) CloudWatch Logs: repeated stack traces or OOMKilled patterns

CloudWatch Logs Insights (generic app logs)
fields @timestamp, @message, @logStream
| filter @message like /ERROR|OOM|Killed|OutOfMemory/
| sort @timestamp desc | limit 100

AWS CLI snippets
- Describe failing tasks:
aws ecs list-tasks --cluster <cluster> --service-name <service> --desired-status STOPPED
aws ecs describe-tasks --cluster <cluster> --tasks <task-arns>

- Check service events:
aws ecs describe-services --cluster <cluster> --services <service>

Common root causes
- Container memory limits too low; memory leak
- CPU throttling under load; insufficient vCPU
- Dependency timeouts (DB/cache) causing retries → resource pressure

Rollback (5 steps)
1) Identify last known good task definition revision
2) Update service to use known-good revision (or image tag)
3) Temporarily increase memory (memoryReservation) if needed for stability
4) Verify error rates and task stability
5) Post-incident: right-size CPU/memory; add alerts on OOMKilled and restarts

