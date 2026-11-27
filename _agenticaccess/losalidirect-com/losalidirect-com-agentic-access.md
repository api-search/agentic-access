---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: losalidirect-com-brands-api-openapi.yml
  format: yaml
  label: Losali Brands API
  slug: losalidirect-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-brands-api-openapi.yml
- filename: losalidirect-com-meta-api-openapi.yml
  format: yaml
  label: Losali Meta API
  slug: losalidirect-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-meta-api-openapi.yml
- filename: losalidirect-com-numbers-api-openapi.yml
  format: yaml
  label: Losali Numbers API
  slug: losalidirect-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-numbers-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Losali Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Losali exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Losali
provider_slug: losalidirect-com
slug: losalidirect-com-agentic-access
source_filename: losalidirect-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/losalidirect-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /numbers\n  method: get\n  operationId: listNumbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /numbers/{number}\n  method: get\n  operationId: getNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{slug}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export.csv\n  method: get\n  operationId: exportCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/losalidirect-com/agentic-access/losalidirect-com-agentic-access.yml
summary_line: 6 operations
tags:
- Telephony
- Expatriates
- French Services
- Web App
- Spanish Entrepreneur
---
