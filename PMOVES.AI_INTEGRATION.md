# PMOVES.AI Integration Guide for AgentGym-RL

## Integration Complete

The PMOVES.AI integration template has been applied to AgentGym-RL.

## Next Steps

### 1. Customize Environment Variables

Edit the following files with your service-specific values:

- `env.shared` - Base environment configuration
- `env.tier-worker` - WORKER tier specific configuration
- `chit/secrets_manifest_v2.yaml` - Add your service's required secrets

### 2. Update Docker Compose

Add the PMOVES.AI environment anchor to your `docker-compose.yml`:

```yaml
services:
  agentgym-rl:
    <<: [*env-tier-worker, *pmoves-healthcheck]
    # Your existing service configuration...
```

### 3. Integrate Health Check

Add the health check endpoint to your service:

```python
from pmoves_health import add_custom_check, get_health_status

@app.get("/healthz")
async def health_check():
    return await get_health_status()
```

### 4. Add Service Announcement

Add NATS service announcement to your startup:

```python
from pmoves_announcer import announce_service

@app.on_event("startup")
async def startup():
    await announce_service(
        slug="agentgym-rl",
        name="AgentGym-RL Training Framework",
        url=f"http://agentgym-rl:0",
        port=0,
        tier="worker"
    )
```

### 5. Test Integration

```bash
# Verify environment variables loaded
docker compose exec agentgym-rl env | grep PMOVES
```

## Service Details

- **Name:** AgentGym-RL Training Framework
- **Slug:** agentgym-rl
- **Tier:** worker
- **Port:** N/A (batch training, no server)
- **Health Check:** N/A
- **NATS Enabled:** False
- **GPU Enabled:** True

## Support

For questions or issues, see the PMOVES.AI documentation.
