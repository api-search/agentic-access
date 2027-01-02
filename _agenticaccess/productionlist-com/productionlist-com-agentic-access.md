---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: productionlist-com-companies-api-openapi.yml
  format: yaml
  label: Production List Companies API
  slug: productionlist-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-companies-api-openapi.yml
- filename: productionlist-com-productions-api-openapi.yml
  format: yaml
  label: Production List Productions API
  slug: productionlist-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-productions-api-openapi.yml
- filename: productionlist-com-taxonomies-api-openapi.yml
  format: yaml
  label: Production List Taxonomies API
  slug: productionlist-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-taxonomies-api-openapi.yml
- filename: productionlist-com-weekly-edition-api-openapi.yml
  format: yaml
  label: Production List Weekly Edition API
  slug: productionlist-com-weekly-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-weekly-edition-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Production List Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Production List exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Production List
provider_slug: productionlist-com
slug: productionlist-com-agentic-access
source_filename: productionlist-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/productionlist-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/productions\n  method: get\n  operationId: listProductions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/productions/{id_or_slug}\n  method: get\n  operationId: getProduction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/productions/changes\n  method: get\n\
  \  operationId: productionChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{id_or_slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxonomies\n  method: get\n  operationId: getTaxonomies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weekly-edition\n  method: get\n  operationId: getWeeklyEdition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/productionlist-com/agentic-access/productionlist-com-agentic-access.yml
summary_line: 7 operations
tags:
- Film
- Television
- Production
- Directory
- Entertainment
---
