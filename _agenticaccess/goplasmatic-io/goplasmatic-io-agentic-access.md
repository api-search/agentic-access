---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 26
api_specs:
- filename: goplasmatic-io-audit-api-openapi.yml
  format: yaml
  label: Plasmatic Audit API
  slug: goplasmatic-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-audit-api-openapi.yml
- filename: goplasmatic-io-backups-api-openapi.yml
  format: yaml
  label: Plasmatic Backups API
  slug: goplasmatic-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-backups-api-openapi.yml
- filename: goplasmatic-io-cache-api-openapi.yml
  format: yaml
  label: Plasmatic Cache API
  slug: goplasmatic-io-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-cache-api-openapi.yml
- filename: goplasmatic-io-circuit-breakers-api-openapi.yml
  format: yaml
  label: Plasmatic Circuit Breakers API
  slug: goplasmatic-io-circuit-breakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-circuit-breakers-api-openapi.yml
- filename: goplasmatic-io-connections-api-openapi.yml
  format: yaml
  label: Plasmatic Connections API
  slug: goplasmatic-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-connections-api-openapi.yml
- filename: goplasmatic-io-cron-api-openapi.yml
  format: yaml
  label: Plasmatic Cron API
  slug: goplasmatic-io-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-cron-api-openapi.yml
- filename: goplasmatic-io-data-api-openapi.yml
  format: yaml
  label: Plasmatic Data API
  slug: goplasmatic-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-data-api-openapi.yml
- filename: goplasmatic-io-deployments-api-openapi.yml
  format: yaml
  label: Plasmatic Deployments API
  slug: goplasmatic-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-deployments-api-openapi.yml
- filename: goplasmatic-io-engine-api-openapi.yml
  format: yaml
  label: Plasmatic Engine API
  slug: goplasmatic-io-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-engine-api-openapi.yml
- filename: goplasmatic-io-functions-api-openapi.yml
  format: yaml
  label: Plasmatic Functions API
  slug: goplasmatic-io-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-functions-api-openapi.yml
- filename: goplasmatic-io-operational-api-openapi.yml
  format: yaml
  label: Plasmatic Operational API
  slug: goplasmatic-io-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-operational-api-openapi.yml
- filename: goplasmatic-io-providers-api-openapi.yml
  format: yaml
  label: Plasmatic Providers API
  slug: goplasmatic-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-providers-api-openapi.yml
- filename: goplasmatic-io-trace-dlq-api-openapi.yml
  format: yaml
  label: Plasmatic Trace DLQ API
  slug: goplasmatic-io-trace-dlq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-trace-dlq-api-openapi.yml
- filename: goplasmatic-io-traces-api-openapi.yml
  format: yaml
  label: Plasmatic Traces API
  slug: goplasmatic-io-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goplasmatic-io/openapi/goplasmatic-io-traces-api-openapi.yml
consequence_counts:
  physical: 4
  read: 26
  safety-critical: 2
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Plasmatic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/admin/connector-packages/{digest}/revocations
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/admin/connectors/circuit-breakers/{key}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/admin/definitions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/admin/definitions/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/admin/deployment-plans
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v2/admin/deployments
operation_count: 48
overview: 'Plasmatic exposes 48 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 16 write, 4 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plasmatic
provider_slug: goplasmatic-io
slug: goplasmatic-io-agentic-access
source_filename: goplasmatic-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/goplasmatic-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 26\n    acting: 22\n  by_consequence:\n    read: 26\n    write: 16\n    safety-critical: 2\n    physical: 4\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v2/admin/audit-logs\n  method: get\n  operationId: list_audit_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/authoring/lint\n  method: post\n  operationId: authoring_lint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/authoring/pack\n  method: post\n  operationId: authoring_pack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/authoring/scaffold\n  method: post\n  operationId: authoring_scaffold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/backups\n  method: get\n  operationId: list_backups\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/backups\n  method: post\n  operationId: create_backup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/cache/namespaces/{namespace}/invalidate\n  method: post\n  operationId: invalidate_namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/channels/{id}/trigger\n  method: post\n  operationId: trigger_channel\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/connections\n  method: get\n  operationId: list_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connections/{id}/revisions\n  method: get\n  operationId: list_connection_revisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connections/{id}/revisions\n  method: post\n  operationId: create_connection_revision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/connections/{id}/revisions/{revision}\n  method: get\n  operationId: get_connection_revision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connections/{id}/revisions/{revision}/probes\n  method: post\n  operationId: probe_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/connector-packages\n  method: get\n  operationId: list_connector_packages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connector-packages\n\
  \  method: post\n  operationId: upload_connector_package\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/connector-packages/{digest}\n  method: get\n  operationId: get_connector_package\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connector-packages/{digest}/admission\n  method: put\n  operationId: admit_connector_package\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/connector-packages/{digest}/revocations\n\
  \  method: post\n  operationId: revoke_connector_package\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/admin/connectors/circuit-breakers\n  method: get\n  operationId: list_circuit_breakers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/connectors/circuit-breakers/{key}\n  method: post\n  operationId: reset_circuit_breaker\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/v2/admin/cron/occurrences\n  method: get\n  operationId: list_occurrences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/cron/occurrences/{id}\n  method: get\n  operationId: get_occurrence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/cron/occurrences/{id}/cancel\n  method: post\n  operationId: cancel_occurrence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/cron/occurrences/{id}/retry\n  method: post\n  operationId: retry_occurrence\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/cron/status\n  method: get\n  operationId: cron_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/definitions\n  method: post\n  operationId: upload_definition\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/definitions/test\n  method: post\n  operationId: test_definition\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/definitions/{digest}\n  method: get\n  operationId: get_definition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/deployment-plans\n  method: post\n  operationId: create_deployment_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/deployments\n\
  \  method: get\n  operationId: list_deployments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/deployments\n  method: post\n  operationId: create_deployment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/deployments/{revision}\n  method: get\n  operationId: get_deployment_revision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/deployments/{revision}/convergence\n  method: get\n  operationId: get_deployment_convergence\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/engine/status\n  method: get\n  operationId: engine_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/functions\n  method: get\n  operationId: list_functions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/runtime-capabilities\n  method: get\n  operationId: get_runtime_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/trace-dlq\n  method: get\n  operationId: list_trace_dlq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/trace-dlq/purge\n  method: post\n  operationId: purge_trace_dlq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/admin/trace-dlq/{id}\n  method: get\n  operationId: get_trace_dlq_entry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/trace-dlq/{id}/requeue\n  method: post\n  operationId: requeue_trace_dlq_entry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v2/admin/traces\n  method: get\n  operationId: list_traces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/admin/traces/{id}\n  method: get\n  operationId: get_trace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/data/{channel}\n  method: post\n  operationId: process_channel_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/data/{channel}/async\n  method: post\n  operationId: submit_channel_request_async\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: liveness_probe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readiness_probe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/goplasmatic-io/agentic-access/goplasmatic-io-agentic-access.yml
summary_line: 48 operations · 22 acting · 2 human-in-the-loop
tags:
- Company
- Services Runtime
- Workflows
- Webhooks
- Rust
- Open Source
- AI Assisted Development
- Low Code
---
