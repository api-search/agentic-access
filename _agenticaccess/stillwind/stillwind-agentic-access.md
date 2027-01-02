---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: stillwind-ai-api-openapi.yml
  format: yaml
  label: Stillwind AI API
  slug: stillwind-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-ai-api-openapi.yml
- filename: stillwind-basic-api-openapi.yml
  format: yaml
  label: Stillwind Basic API
  slug: stillwind-basic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stillwind/openapi/stillwind-basic-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stillwind Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Stillwind exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stillwind
provider_slug: stillwind
slug: stillwind-agentic-access
source_filename: stillwind-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/stillwind-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v0/ai/parts/search\n  method: get\n  operationId: getApiV0AiPartsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/ai/parts/search/{request_id}\n  method: get\n  operationId: getApiV0AiPartsSearchByRequest_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v0/ai/parts/replacements\n  method: get\n  operationId: getApiV0AiPartsReplacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/ai/parts/replacements\n  method: post\n  operationId: postApiV0AiPartsReplacements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/parts\n  method: get\n  operationId: getApiV0Parts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/parts/{id}\n  method: get\n  operationId: getApiV0PartsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/manufacturers\n  method: get\n  operationId: getApiV0Manufacturers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/manufacturers/{manufacturer_id}\n  method: get\n  operationId: getApiV0ManufacturersByManufacturer_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/manufacturers/{manufacturer_id}/parts\n  method: get\n  operationId: getApiV0ManufacturersByManufacturer_idParts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stillwind/agentic-access/stillwind-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Electronics
- PCB Design
- Electronic Components
- EDA
- Search
- Artificial Intelligence
---
