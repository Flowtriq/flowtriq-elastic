# Flowtriq DDoS Detection

The Flowtriq integration receives DDoS detection events from a [Flowtriq](https://flowtriq.com) deployment and normalizes them into Elastic Common Schema (ECS) for analysis in Kibana.

## Overview

Flowtriq is a network DDoS detection system that monitors traffic flows on infrastructure nodes. When an attack is detected, Flowtriq fires webhook events at two lifecycle points:

- **attack_start** -- an attack has been identified and is in progress.
- **attack_end** -- the attack has been resolved or mitigated.

This integration listens on an HTTP endpoint for those events, processes them through an ingest pipeline that maps fields to ECS, and indexes them into Elasticsearch.

## Setup

### 1. Install the integration

In Kibana, go to **Management > Integrations**, search for **Flowtriq**, and click **Add Flowtriq**.

### 2. Configure the HTTP listener

| Setting | Default | Description |
|---------|---------|-------------|
| Listen Port | `8080` | TCP port the Elastic Agent HTTP endpoint listens on. |
| Secret Header | `X-Flowtriq-Signature` | Header that carries the HMAC signature. |
| HMAC Secret | *(empty)* | Shared secret for signature verification. Must match the Flowtriq webhook config. |

### 3. Configure Flowtriq to send events

In the Flowtriq dashboard, navigate to **Settings > Integrations > Generic Webhook** and create a new webhook:

- **URL**: `http://<elastic-agent-host>:<listen_port>/`
- **Secret**: the same HMAC secret configured above.

Alternatively, use the **Elasticsearch** integration type in Flowtriq to send events directly. The ingest pipeline handles both payload formats (webhook envelope and direct Elasticsearch document).

## Data streams

### Incidents

DDoS incident events, one document per lifecycle event (start and end).

**Exported fields**

| Field | Type | Description |
|-------|------|-------------|
| `@timestamp` | date | Event timestamp. |
| `flowtriq.incident.id` | keyword | Numeric incident ID. |
| `flowtriq.incident.uuid` | keyword | Incident UUID. |
| `flowtriq.incident.attack_family` | keyword | Attack classification (e.g., udp_flood, syn_flood, dns_amplification). |
| `flowtriq.incident.severity` | keyword | Severity: low, medium, high, critical. |
| `flowtriq.incident.confidence` | integer | Detection confidence score (0-100). |
| `flowtriq.incident.peak_pps` | long | Peak packets per second. |
| `flowtriq.incident.peak_bps` | long | Peak bits per second. |
| `flowtriq.incident.source_ip_count` | integer | Distinct source IPs in the attack. |
| `flowtriq.incident.status` | keyword | Incident status: active, resolved, mitigated. |
| `flowtriq.incident.started_at` | date | Attack start time. |
| `flowtriq.incident.resolved_at` | date | Attack end time (null while active). |
| `flowtriq.incident.duration_seconds` | integer | Attack duration in seconds. |
| `flowtriq.incident.dashboard_url` | keyword | Link to the Flowtriq dashboard for this incident. |
| `flowtriq.node.name` | keyword | Monitored node name. |
| `flowtriq.node.ip_address` | ip | Monitored node IP. |
| `flowtriq.event_type` | keyword | Lifecycle event: attack_start or attack_end. |
| `event.kind` | keyword | ECS: always `alert`. |
| `event.category` | keyword | ECS: `network`, `intrusion_detection`. |
| `event.severity` | long | ECS numeric severity (1-4). |
| `event.start` | date | ECS: copied from started_at. |
| `event.end` | date | ECS: copied from resolved_at. |
| `event.duration` | long | ECS: duration in nanoseconds. |
| `observer.name` | keyword | ECS: node name. |
| `observer.ip` | ip | ECS: node IP. |

## Dashboards

The integration ships with an **Overview** dashboard that provides:

- Attack timeline showing incidents over time.
- Severity breakdown across all incidents.
- Top attack types by frequency.
- Most targeted nodes.
- Peak traffic metrics (pps and bps).

## Compatibility

- Elastic Stack 8.0.0 or later.
- Flowtriq dashboard v1.9.0 or later (webhook and Elasticsearch export).
