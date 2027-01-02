---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: probe402-com-badge-api-openapi.yml
  format: yaml
  label: probe402 Badge API
  slug: probe402-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-badge-api-openapi.yml
- filename: probe402-com-chain-api-openapi.yml
  format: yaml
  label: probe402 Chain API
  slug: probe402-com-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-chain-api-openapi.yml
- filename: probe402-com-coverage-api-openapi.yml
  format: yaml
  label: probe402 Coverage API
  slug: probe402-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-coverage-api-openapi.yml
- filename: probe402-com-grade-api-openapi.yml
  format: yaml
  label: probe402 Grade API
  slug: probe402-com-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-grade-api-openapi.yml
- filename: probe402-com-history-api-openapi.yml
  format: yaml
  label: probe402 History API
  slug: probe402-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-history-api-openapi.yml
- filename: probe402-com-mcp-api-openapi.yml
  format: yaml
  label: probe402 MCP API
  slug: probe402-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-mcp-api-openapi.yml
- filename: probe402-com-networks-api-openapi.yml
  format: yaml
  label: probe402 Networks API
  slug: probe402-com-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-networks-api-openapi.yml
- filename: probe402-com-rubric-api-openapi.yml
  format: yaml
  label: probe402 Rubric API
  slug: probe402-com-rubric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probe402-com/openapi/probe402-com-rubric-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: probe402 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'probe402 exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: probe402
provider_slug: probe402-com
slug: probe402-com-agentic-access
source_filename: probe402-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/probe402-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/history/30/{endpoint_id}\n  method: get\n  operationId: history_depth_30\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/180/{endpoint_id}\n  method: get\n  operationId: history_depth_180\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/history/full/{endpoint_id}\n  method: get\n  operationId: history_depth_full\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grade/{endpoint_id}\n  method: get\n  operationId: grade_free\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grade/{endpoint_id}/now\n  method: get\n  operationId: current_reading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grade\n  method: get\n  operationId: grade_by_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId: coverage\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /networks\n  method: get\n  operationId: networks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain\n  method: get\n  operationId: chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/{date}\n  method: get\n  operationId: day_manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rubric\n  method: get\n  operationId: rubric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{endpoint_id}\n  method: get\n  operationId: badge\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/probe402-com/agentic-access/probe402-com-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Machine Commerce
- Measurements
- Evidence
- Independent
- Payments
---
