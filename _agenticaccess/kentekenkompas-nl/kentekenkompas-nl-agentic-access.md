---
acting_count: 0
action_class_counts:
  connected: 28
api_specs:
- filename: kentekenkompas-nl-answers-api-openapi.yml
  format: yaml
  label: KentekenKompas Answers API
  slug: kentekenkompas-nl-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-answers-api-openapi.yml
- filename: kentekenkompas-nl-discovery-api-openapi.yml
  format: yaml
  label: KentekenKompas Discovery API
  slug: kentekenkompas-nl-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-discovery-api-openapi.yml
- filename: kentekenkompas-nl-fuel-api-openapi.yml
  format: yaml
  label: KentekenKompas Fuel API
  slug: kentekenkompas-nl-fuel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-fuel-api-openapi.yml
- filename: kentekenkompas-nl-models-api-openapi.yml
  format: yaml
  label: KentekenKompas Models API
  slug: kentekenkompas-nl-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-models-api-openapi.yml
- filename: kentekenkompas-nl-provenance-api-openapi.yml
  format: yaml
  label: KentekenKompas Provenance API
  slug: kentekenkompas-nl-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-provenance-api-openapi.yml
- filename: kentekenkompas-nl-search-api-openapi.yml
  format: yaml
  label: KentekenKompas Search API
  slug: kentekenkompas-nl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-search-api-openapi.yml
- filename: kentekenkompas-nl-terms-api-openapi.yml
  format: yaml
  label: KentekenKompas Terms API
  slug: kentekenkompas-nl-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kentekenkompas-nl/openapi/kentekenkompas-nl-terms-api-openapi.yml
consequence_counts:
  read: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KentekenKompas Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'KentekenKompas exposes 28 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KentekenKompas
provider_slug: kentekenkompas-nl
slug: kentekenkompas-nl-agentic-access
source_filename: kentekenkompas-nl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kentekenkompas-nl-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 28\n  by_consequence:\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: head\n  operationId: headApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: head\n  operationId: headHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: head\n  operationId: headMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: head\n  operationId: headModels\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}\n  method: get\n  operationId: getModelKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}\n  method: head\n  operationId: headModelKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}/answers\n  method: get\n  operationId: listModelAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}/answers\n  method: head\n  operationId: headModelAnswers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}/comparisons\n  method: get\n  operationId: compareModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{modelKey}/comparisons\n  method: head\n  operationId: headComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers/{answerId}\n  method: get\n  operationId: getAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers/{answerId}\n  method: head\n  operationId: headAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/knowledge/search\n  method:\
  \ get\n  operationId: searchVehicleKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/knowledge/search\n  method: head\n  operationId: headSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terms/{termKey}\n  method: get\n  operationId: getTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terms/{termKey}\n  method: head\n  operationId: headTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: head\n  operationId: headSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{sourceId}\n  method: get\n  operationId: getSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{sourceId}\n  method: head\n  operationId: headSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel-prices/latest\n  method: get\n  operationId: getFuelPriceContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fuel-prices/latest\n  method: head\n  operationId: headFuelPriceContext\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: head\n  operationId: headOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kentekenkompas-nl/agentic-access/kentekenkompas-nl-agentic-access.yml
summary_line: 28 operations
tags:
- Company
- Automotive
- Data
- Netherlands
- Vehicles
---
