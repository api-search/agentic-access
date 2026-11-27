---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: jawnestawki-pl-miasta-api-openapi.yml
  format: yaml
  label: Jawne Stawki Miasta API
  slug: jawnestawki-pl-miasta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-miasta-api-openapi.yml
- filename: jawnestawki-pl-porownaj-api-openapi.yml
  format: yaml
  label: Jawne Stawki Porownaj API
  slug: jawnestawki-pl-porownaj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-porownaj-api-openapi.yml
- filename: jawnestawki-pl-rankingi-api-openapi.yml
  format: yaml
  label: Jawne Stawki Rankingi API
  slug: jawnestawki-pl-rankingi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-rankingi-api-openapi.yml
- filename: jawnestawki-pl-status-api-openapi.yml
  format: yaml
  label: Jawne Stawki Status API
  slug: jawnestawki-pl-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-status-api-openapi.yml
- filename: jawnestawki-pl-zawody-api-openapi.yml
  format: yaml
  label: Jawne Stawki Zawody API
  slug: jawnestawki-pl-zawody-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jawnestawki-pl/openapi/jawnestawki-pl-zawody-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jawne Stawki Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Jawne Stawki exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jawne Stawki
provider_slug: jawnestawki-pl
slug: jawnestawki-pl-agentic-access
source_filename: jawnestawki-pl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/jawnestawki-pl-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /zawody\n  method: get\n  operationId: searchOccupations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zawody/{slug}\n  method: get\n  operationId: getSalary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /porownaj\n  method: get\n  operationId: compareOccupations\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /miasta\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /miasta/{slug}\n  method: get\n  operationId: getCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rankingi\n  method: get\n  operationId: getRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jawnestawki-pl/agentic-access/jawnestawki-pl-agentic-access.yml
summary_line: 7 operations
tags:
- Salary
- Poland
- Job
- Open Data
---
