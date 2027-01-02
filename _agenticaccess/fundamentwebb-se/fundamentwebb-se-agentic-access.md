---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: fundamentwebb-se-company-api-openapi.yml
  format: yaml
  label: Fundament Company API
  slug: fundamentwebb-se-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-company-api-openapi.yml
- filename: fundamentwebb-se-financials-api-openapi.yml
  format: yaml
  label: Fundament Financials API
  slug: fundamentwebb-se-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-financials-api-openapi.yml
- filename: fundamentwebb-se-free-api-openapi.yml
  format: yaml
  label: Fundament Free API
  slug: fundamentwebb-se-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fundamentwebb-se/openapi/fundamentwebb-se-free-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fundament Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Fundament exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fundament
provider_slug: fundamentwebb-se
slug: fundamentwebb-se-agentic-access
source_filename: fundamentwebb-se-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/fundamentwebb-se-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/{country}/company/{id}\n  method: get\n  operationId: getCompanyByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/company/{id}/financials\n  method: get\n  operationId: getCompanyFinancialsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/{country}/validate/{id}\n  method: get\n  operationId: validateCompanyId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company/{orgnr}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fundamentwebb-se/agentic-access/fundamentwebb-se-agentic-access.yml
summary_line: 4 operations
tags:
- Web Agency
- Web Design
- Small Business
- Sweden
- Jönköping
---
