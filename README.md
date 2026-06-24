# Flowtriq Elastic Integration

Elastic Integration package for ingesting DDoS detection events from [Flowtriq](https://flowtriq.com) into the Elastic Stack.

## What this is

This repository contains an [Elastic Integration](https://www.elastic.co/guide/en/integrations-developer-guide/current/what-is-an-integration.html) package that:

- Receives DDoS incident events from a Flowtriq deployment via HTTP endpoint (or accepts documents sent by Flowtriq's native Elasticsearch export).
- Normalizes all fields into the Elastic Common Schema (ECS).
- Provides field mappings, an ingest pipeline, and a pre-built Kibana dashboard.

The package is structured for submission to the [elastic/integrations](https://github.com/elastic/integrations) repository.

## Package layout

```
packages/flowtriq/
  manifest.yml                          # Package metadata
  changelog.yml                         # Version history
  docs/README.md                        # User-facing documentation
  img/flowtriq-logo.svg                 # Integration icon
  data_stream/incidents/
    manifest.yml                        # Data stream config (http_endpoint input)
    fields/fields.yml                   # Flowtriq-specific field definitions
    fields/ecs.yml                      # ECS field references
    elasticsearch/ingest_pipeline/
      default.yml                       # Ingest pipeline (JSON parse, field mapping, ECS)
  kibana/dashboard/
    flowtriq-overview.json              # Pre-built Kibana dashboard
  _dev/build/docs/README.md             # Developer/testing notes
```

## Supported payload formats

The ingest pipeline accepts two formats:

1. **Flowtriq Elasticsearch export** -- flat document with fields like `incident_id`, `attack_family`, `node_name` at the root level.
2. **Flowtriq webhook envelope** -- structured payload with `incident` and `node` sub-objects.

Both are normalized into the same `flowtriq.incident.*` and `flowtriq.node.*` field namespace.

## Development

Requires the [elastic-package](https://github.com/elastic/elastic-package) CLI:

```bash
cd packages/flowtriq
elastic-package lint
elastic-package build
```

## Fields reference

See [packages/flowtriq/docs/README.md](packages/flowtriq/docs/README.md) for the full exported fields table.
