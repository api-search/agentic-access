---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: greenpixie-rate-cards-api-openapi.yml
  format: yaml
  label: Greenpixie Rate cards API
  slug: greenpixie-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenpixie/openapi/greenpixie-rate-cards-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Greenpixie Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Greenpixie exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Greenpixie
provider_slug: greenpixie
slug: greenpixie-agentic-access
source_filename: greenpixie-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/greenpixie-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ratecards\n  method: get\n  operationId: list_ratecards_v1_ratecards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ratecards/cloud/{provider}/{granularity}\n  method: get\n  operationId: get_cloud_ratecard_v1_ratecards_cloud__provider___granularity__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/ratecards/grid/{granularity}\n  method: get\n  operationId: get_grid_ratecard_v1_ratecards_grid__granularity__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ratecards/ai\n  method: get\n  operationId: get_ai_ratecard_v1_ratecards_ai_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/greenpixie/agentic-access/greenpixie-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Sustainability
- Green Ops
- FinOps
- Carbon Emissions
- Cloud Computing
- Artificial Intelligence
---
