# Development

## Building

This package follows the [Elastic Integrations](https://github.com/elastic/integrations) format version 3.0.0.

To build and validate locally:

```bash
# Install elastic-package CLI
go install github.com/elastic/elastic-package@latest

# Validate the package
elastic-package lint

# Build
elastic-package build

# Run stack tests (requires Docker)
elastic-package stack up -d
elastic-package test
```

## Testing with Flowtriq

Send a sample event to the HTTP endpoint:

```bash
curl -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -d '{
    "@timestamp": "2026-06-24T12:00:00Z",
    "event_type": "attack_start",
    "incident_id": 4821,
    "severity": "high",
    "attack_family": "udp_flood",
    "peak_pps": 1250000,
    "peak_bps": 8500000000,
    "source_ip_count": 3400,
    "confidence": 94,
    "status": "active",
    "started_at": "2026-06-24T11:58:32Z",
    "resolved_at": null,
    "node_name": "edge-us-east-1",
    "node_ip": "203.0.113.10",
    "source": "flowtriq",
    "labels": {"integration": "flowtriq"},
    "dashboard_url": "https://flowtriq.com/dashboard/incident?id=4821"
  }'
```

Or use the webhook envelope format:

```bash
curl -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -d '{
    "source": "flowtriq",
    "event_type": "attack_start",
    "timestamp": "2026-06-24T12:00:00Z",
    "incident": {
      "id": 4821,
      "severity": "high",
      "attack_family": "udp_flood",
      "peak_pps": 1250000,
      "peak_bps": 8500000000,
      "source_ip_count": 3400,
      "status": "active",
      "started_at": "2026-06-24T11:58:32Z",
      "resolved_at": null,
      "duration_seconds": 0,
      "dashboard_url": "https://flowtriq.com/dashboard/incident?id=4821"
    },
    "node": {
      "name": "edge-us-east-1",
      "ip_address": "203.0.113.10"
    }
  }'
```
