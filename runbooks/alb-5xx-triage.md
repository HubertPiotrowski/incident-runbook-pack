# ALB 5xx Spike — Triage Runbook

Signals
- CloudWatch metric AWS/ApplicationELB: HTTPCode_ELB_5XX and TargetResponseTime
- Error budget burndown / page triggered
- Logs show 5xx responses or upstream timeouts

Immediate checks (2–5 min)
1) Is the target group healthy? Any sudden target health drops?
2) Recent deploy? Rollback candidate available?
3) Upstream service (ECS task/RDS) CPU/memory throttling?

CloudWatch (dashboards/graphs)
- View 5XXCount and TargetResponseTime around incident window
- Correlate with ECS service CPUUtilization/MemoryUtilization

CloudWatch Logs Insights (generic patterns)
- If ALB access logs are in CloudWatch (often in S3 instead):
fields @timestamp, @message
| filter @message like / 5\d\d / or @message like /ELB-5xx/
| sort @timestamp desc | limit 100

AWS CLI snippets
- Get ALB 5XXCount (last 30 min):
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_ELB_5XX_Count \
  --statistics Sum --period 300 \
  --start-time "$(date -u -v-30M +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --dimensions Name=LoadBalancer,Value=<lb-name>

Common root causes
- Upstream tasks returning 5xx due to app error or dependency outage
- Slow DB → timeouts → ALB 5xx
- Misconfigured health checks or sudden target deregistration

Rollback (5 steps)
1) Identify last known good image tag
2) Update ECS task definition to known-good image
3) Update ECS service to use that task definition
4) Verify healthy targets (ALB target group) and drop in 5xx
5) Post-incident: document fix; add regression check in CI

