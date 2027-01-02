---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: 2050-materials-com-authentication-api-openapi.yml
  format: yaml
  label: 2050 Materials Authentication API
  slug: 2050-materials-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-authentication-api-openapi.yml
- filename: 2050-materials-com-best-match-api-openapi.yml
  format: yaml
  label: 2050 Materials Best Match API
  slug: 2050-materials-com-best-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-best-match-api-openapi.yml
- filename: 2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
  format: yaml
  label: 2050 Materials Early-stage carbon estimation API
  slug: 2050-materials-com-early-stage-carbon-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-early-stage-carbon-estimation-api-openapi.yml
- filename: 2050-materials-com-materials-api-openapi.yml
  format: yaml
  label: 2050 Materials Materials API
  slug: 2050-materials-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-materials-api-openapi.yml
- filename: 2050-materials-com-products-api-openapi.yml
  format: yaml
  label: 2050 Materials Products API
  slug: 2050-materials-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2050-materials-com/openapi/2050-materials-com-products-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 2050 Materials Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: '2050 Materials exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 2050 Materials
provider_slug: 2050-materials-com
slug: 2050-materials-com-agentic-access
source_filename: 2050-materials-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/2050-materials-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 2\n    connected: 7\n  by_consequence:\n    write: 2\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /get_best_match/\n  method: post\n  operationId: get_best_match_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get_co2_warming_potential\n  method: get\n  operationId: get_co2_warming_potential_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_generic_material_filters/\n  method: get\n  operationId: get_generic_material_filters_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_generic_materials\n  method: get\n  operationId: get_generic_materials_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_product_filters/\n  method: get\n  operationId: get_product_filters_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_products\n  method: get\n  operationId: get_products_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_products_open_api\n  method: get\n  operationId: get_products_open_api_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/getapitoken/\n  method: get\n  operationId: token_getapitoken_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/refresh/\n  method: post\n  operationId: token_refresh_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/2050-materials-com/agentic-access/2050-materials-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Company
- Construction
- Embodied Carbon
- Sustainability
- Life Cycle Assessment
- EPD
- Building Materials
- Climate
---
