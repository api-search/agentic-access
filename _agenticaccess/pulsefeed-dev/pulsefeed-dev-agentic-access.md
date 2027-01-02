---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: pulsefeed-dev-badge-api-openapi.yml
  format: yaml
  label: PulseFeed Badge API
  slug: pulsefeed-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-badge-api-openapi.yml
- filename: pulsefeed-dev-changes-json-api-openapi.yml
  format: yaml
  label: PulseFeed Changes.json API
  slug: pulsefeed-dev-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-changes-json-api-openapi.yml
- filename: pulsefeed-dev-data-api-openapi.yml
  format: yaml
  label: PulseFeed Data API
  slug: pulsefeed-dev-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-data-api-openapi.yml
- filename: pulsefeed-dev-data-json-api-openapi.yml
  format: yaml
  label: PulseFeed Data.json API
  slug: pulsefeed-dev-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-data-json-api-openapi.yml
- filename: pulsefeed-dev-flow-api-openapi.yml
  format: yaml
  label: PulseFeed Flow API
  slug: pulsefeed-dev-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-flow-api-openapi.yml
- filename: pulsefeed-dev-incidents-json-api-openapi.yml
  format: yaml
  label: PulseFeed Incidents.json API
  slug: pulsefeed-dev-incidents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-incidents-json-api-openapi.yml
- filename: pulsefeed-dev-mcp-api-openapi.yml
  format: yaml
  label: PulseFeed MCP API
  slug: pulsefeed-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-mcp-api-openapi.yml
- filename: pulsefeed-dev-momentum-api-openapi.yml
  format: yaml
  label: PulseFeed Momentum API
  slug: pulsefeed-dev-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-momentum-api-openapi.yml
- filename: pulsefeed-dev-pulse-api-openapi.yml
  format: yaml
  label: PulseFeed Pulse API
  slug: pulsefeed-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-pulse-api-openapi.yml
- filename: pulsefeed-dev-reports-json-api-openapi.yml
  format: yaml
  label: PulseFeed Reports.json API
  slug: pulsefeed-dev-reports-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-reports-json-api-openapi.yml
- filename: pulsefeed-dev-status-json-api-openapi.yml
  format: yaml
  label: PulseFeed Status.json API
  slug: pulsefeed-dev-status-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-status-json-api-openapi.yml
- filename: pulsefeed-dev-trust-api-openapi.yml
  format: yaml
  label: PulseFeed Trust API
  slug: pulsefeed-dev-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-trust-api-openapi.yml
- filename: pulsefeed-dev-trust-score-json-api-openapi.yml
  format: yaml
  label: PulseFeed Trust Score.json API
  slug: pulsefeed-dev-trust-score-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-trust-score-json-api-openapi.yml
- filename: pulsefeed-dev-verify-api-openapi.yml
  format: yaml
  label: PulseFeed Verify API
  slug: pulsefeed-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-verify-api-openapi.yml
- filename: pulsefeed-dev-whales-api-openapi.yml
  format: yaml
  label: PulseFeed Whales API
  slug: pulsefeed-dev-whales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsefeed-dev/openapi/pulsefeed-dev-whales-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PulseFeed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'PulseFeed exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PulseFeed
provider_slug: pulsefeed-dev
slug: pulsefeed-dev-agentic-access
source_filename: pulsefeed-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/pulsefeed-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /pulse\n  method: get\n  operationId: get_pulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whales\n  method: get\n  operationId: get_whales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flow\n  method: get\n  operationId: get_flow\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /momentum\n  method: get\n  operationId: get_momentum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust\n  method: get\n  operationId: get_trust\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/history\n  method: get\n  operationId: get_trust_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/dataset\n  method: get\n  operationId: get_trust_dataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/full\n  method: get\n  operationId:\
  \ get_data_full\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/drift/history\n  method: get\n  operationId: get_mcp_drift_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents.json\n  method: get\n  operationId: get_incidents_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data.json\n  method: get\n  operationId: get_data_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/sample\n  method: get\n  operationId: get_data_sample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: get\n  operationId: get_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: get_status_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes.json\n  method: get\n  operationId: get_changes_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports.json\n  method: get\n  operationId: get_reports_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust-score.json\n  method: get\n  operationId: get_trust_score_json\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/drift.json\n  method: get\n  operationId: get_mcp_drift_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/drift.rss\n  method: get\n  operationId: get_mcp_drift_rss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/mcp.svg\n  method: get\n  operationId: get_badge_mcp_svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pulsefeed-dev/agentic-access/pulsefeed-dev-agentic-access.yml
summary_line: 20 operations
tags:
- Fintech
- Trust
- Artificial Intelligence
- Payments
- Security
---
