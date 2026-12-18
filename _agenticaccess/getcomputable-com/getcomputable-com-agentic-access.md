---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: getcomputable-com-index-api-openapi.yml
  format: yaml
  label: Computable Index API
  slug: getcomputable-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-index-api-openapi.yml
- filename: getcomputable-com-methodology-api-openapi.yml
  format: yaml
  label: Computable Methodology API
  slug: getcomputable-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-methodology-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Computable Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Computable exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Computable
provider_slug: getcomputable-com
slug: getcomputable-com-agentic-access
source_filename: getcomputable-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getcomputable-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/index/{sku}/coverage/{observed_at}\n  method: get\n  operationId: getIndexCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index/{sku}/history\n  method: get\n  operationId: getIndexHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index/{sku}/latest\n\
  \  method: get\n  operationId: getLatestIndexValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index/{sku}/observations/{observed_at}\n  method: get\n  operationId: getIndexObservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/index/{sku}/settlement\n  method: get\n  operationId: getIndexSettlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/methodology\n  method: get\n  operationId: getIndexMethodology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getcomputable-com/agentic-access/getcomputable-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- GPU Compute
- Price Index
- Marketplace
- AI Agents
- MCP
- Market Data
- Infrastructure
---
