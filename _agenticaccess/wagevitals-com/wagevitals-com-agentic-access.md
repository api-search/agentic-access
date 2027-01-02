---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: wagevitals-com-california-cna-programs-json-api-openapi.yml
  format: yaml
  label: WageVitals California Cna Programs.json API
  slug: wagevitals-com-california-cna-programs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagevitals-com/openapi/wagevitals-com-california-cna-programs-json-api-openapi.yml
- filename: wagevitals-com-cna-rules-json-api-openapi.yml
  format: yaml
  label: WageVitals Cna Rules.json API
  slug: wagevitals-com-cna-rules-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagevitals-com/openapi/wagevitals-com-cna-rules-json-api-openapi.yml
- filename: wagevitals-com-index-json-api-openapi.yml
  format: yaml
  label: WageVitals Index.json API
  slug: wagevitals-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagevitals-com/openapi/wagevitals-com-index-json-api-openapi.yml
- filename: wagevitals-com-wages-api-openapi.yml
  format: yaml
  label: WageVitals Wages API
  slug: wagevitals-com-wages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagevitals-com/openapi/wagevitals-com-wages-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WageVitals Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'WageVitals exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WageVitals
provider_slug: wagevitals-com
slug: wagevitals-com-agentic-access
source_filename: wagevitals-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/wagevitals-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wages/{job}.json\n  method: get\n  operationId: getWages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cna-rules.json\n  method: get\n  operationId: getCnaRules\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /california-cna-programs.json\n  method: get\n  operationId: getCaliforniaPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wagevitals-com/agentic-access/wagevitals-com-agentic-access.yml
summary_line: 4 operations
tags:
- Healthcare
- Data
- Open Data
- Salaries
- CNA
---
