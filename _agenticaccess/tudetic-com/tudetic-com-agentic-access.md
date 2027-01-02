---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: tudetic-com-compatibility-api-openapi.yml
  format: yaml
  label: Tudela Trading S.L. Compatibility API
  slug: tudetic-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tudetic-com/openapi/tudetic-com-compatibility-api-openapi.yml
- filename: tudetic-com-products-api-openapi.yml
  format: yaml
  label: Tudela Trading S.L. Products API
  slug: tudetic-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tudetic-com/openapi/tudetic-com-products-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tudela Trading S.L. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Tudela Trading S.L. exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tudela Trading S.L.
provider_slug: tudetic-com
slug: tudetic-com-agentic-access
source_filename: tudetic-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tudetic-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /ai/v1/products/search/\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/v1/products/get/\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/v1/compatibility/check/\n  method: get\n  operationId:\
  \ checkVehicleCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tudetic-com/agentic-access/tudetic-com-agentic-access.yml
summary_line: 3 operations
tags:
- E-Commerce
- Retail
- Spare Parts
- Spain
- Logistics
---
