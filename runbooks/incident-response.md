# Runbook: Incident Response

## Severity Levels

| Level | Description | Response Time |
|---|---|---|
| P1 | Service completely down, users affected | Immediate |
| P2 | Degraded performance, partial outage | < 15 min |
| P3 | Minor issue, workaround available | < 2 hours |

## Detection

The Coder Agent monitors services every 5 minutes. On failure:
1. Posts alert to `#incidents` Slack channel
2. Sends email from `coder@vibedevx.com`
3. Logs incident in Notion

## Response Steps

### 1. Acknowledge
```
# In Slack #incidents channel
/coder check gateway health and logs
```

### 2. Diagnose
```
# Ask Coder Agent
Show me the last 100 lines of gateway logs
```

### 3. Fix Options

**Option A — Redeploy**
```
Deploy the gateway service
```

**Option B — Rollback**
```
Rollback gateway to the previous revision
```

**Option C — Scale**
```bash
gcloud run services update vibetrade-gateway \
  --min-instances 1 \
  --region europe-west3
```

### 4. Verify
```
Check health of all VibeTrade services
```

### 5. Post-mortem
Ask the Coder Agent to write a post-mortem to Notion.
