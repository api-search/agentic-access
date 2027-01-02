---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: healthrecordrights-com-cases-api-openapi.yml
  format: yaml
  label: Health Record Rights Cases API
  slug: healthrecordrights-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-cases-api-openapi.yml
- filename: healthrecordrights-com-countries-api-openapi.yml
  format: yaml
  label: Health Record Rights Countries API
  slug: healthrecordrights-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-countries-api-openapi.yml
- filename: healthrecordrights-com-health-record-rights-index-api-api-openapi.yml
  format: yaml
  label: Health Record Rights Health Record Rights Index API
  slug: healthrecordrights-com-health-record-rights-index-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-health-record-rights-index-api-api-openapi.yml
- filename: healthrecordrights-com-method-api-openapi.yml
  format: yaml
  label: Health Record Rights Method API
  slug: healthrecordrights-com-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-method-api-openapi.yml
- filename: healthrecordrights-com-openapi-json-api-openapi.yml
  format: yaml
  label: Health Record Rights Openapi.json API
  slug: healthrecordrights-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-openapi-json-api-openapi.yml
- filename: healthrecordrights-com-states-api-openapi.yml
  format: yaml
  label: Health Record Rights States API
  slug: healthrecordrights-com-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthrecordrights-com/openapi/healthrecordrights-com-states-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Health Record Rights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Health Record Rights exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Health Record Rights
provider_slug: healthrecordrights-com
slug: healthrecordrights-com-agentic-access
source_filename: healthrecordrights-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/healthrecordrights-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries/{iso3}\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/{usps}\n  method: get\n  operationId: getState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/compare\n  method: get\n  operationId: compareStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases\n  method: get\n  operationId: listCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}\n  method: get\n\
  \  operationId: getCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /method\n  method: get\n  operationId: getMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/healthrecordrights-com/agentic-access/healthrecordrights-com-agentic-access.yml
summary_line: 10 operations
tags:
- Health
- Data
- Privacy
- Patient Rights
- Index
---
