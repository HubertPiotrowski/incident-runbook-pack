# AWS CLI Snippets

ALB — 5XX Count (last 30 minutes)
```
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_ELB_5XX_Count \
  --statistics Sum --period 300 \
  --start-time "$(date -u -v-30M +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --dimensions Name=LoadBalancer,Value=<lb-name>
```

ECS — Describe failing tasks
```
aws ecs list-tasks --cluster <cluster> --service-name <service> --desired-status STOPPED
aws ecs describe-tasks --cluster <cluster> --tasks <task-arns>
```

RDS — DatabaseConnections (last 60 minutes)
```
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS --metric-name DatabaseConnections \
  --statistics Maximum --period 300 \
  --start-time "$(date -u -v-60M +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --dimensions Name=DBInstanceIdentifier,Value=<db-id>
```

