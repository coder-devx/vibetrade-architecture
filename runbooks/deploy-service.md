# Runbook: Deploy a Service

> Ask the Coder Agent: *"Deploy the gateway service"*

## Steps

1. **Verify the service name** — valid values: `gateway`, `market-data`
2. **Check current health** before deploying
3. **Trigger Cloud Run deploy** from source
4. **Verify** the new revision is healthy

## Via Coder Agent (recommended)
```
Deploy the gateway service
```
The agent will confirm, deploy, and post a Slack notification.

## Manual (gcloud CLI)
```bash
# Gateway
gcloud run deploy vibetrade-gateway \
  --source /Users/ro/Projects/vibetrade/vibetrade-backend/gateway \
  --region europe-west3 \
  --project vibetrade-space

# Market Data
gcloud run deploy vibetrade-market-data \
  --source /Users/ro/Projects/vibetrade/vibetrade-backend/market-data \
  --region europe-west3 \
  --project vibetrade-space
```

## Rollback
```bash
gcloud run services update-traffic SERVICE_NAME \
  --to-revisions PREVIOUS_REVISION=100 \
  --region europe-west3
```
