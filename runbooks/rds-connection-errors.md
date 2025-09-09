# RDS Connection/Timeout/Auth Errors — Triage Runbook

Signals
- App logs show timeouts/auth failures to the DB
- Increased latency and error rate in app

Immediate checks (2–5 min)
1) CloudWatch metrics: DatabaseConnections, FreeableMemory, CPUUtilization
2) RDS Events: failovers, parameter changes, maintenance
3) Security groups, network reachability, and credentials rotation

CloudWatch Logs Insights (app logs)
fields @timestamp, @message
| filter @message like /timeout|ECONNRESET|Too many connections|password authentication failed/
| sort @timestamp desc | limit 100

AWS CLI snippets
- DB connections (CW metric, 5m periods, 1h window):
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS --metric-name DatabaseConnections \
  --statistics Maximum --period 300 \
  --start-time "$(date -u -v-60M +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --dimensions Name=DBInstanceIdentifier,Value=<db-id>

Common root causes
- Connection pool exhaustion (max_connections too low, pool settings too high)
- Network/SG changes blocking access
- Credential rotation not updated in app/task definition

Rollback (5 steps)
1) Revert to previous working app image or config
2) Temporarily reduce app concurrency to stabilize connections
3) If safe, increase max_connections or scale DB vertically (short-term)
4) Verify error rate and latency normalization
5) Post-incident: tune pool settings; add connectivity health checks

