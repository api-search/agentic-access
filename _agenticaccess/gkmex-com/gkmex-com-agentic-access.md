---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: gkmex-com-cranes-api-openapi.yml
  format: yaml
  label: Gkmex Cranes Cranes API
  slug: gkmex-com-cranes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gkmex-com/openapi/gkmex-com-cranes-api-openapi.yml
- filename: gkmex-com-health-api-openapi.yml
  format: yaml
  label: Gkmex Cranes Health API
  slug: gkmex-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gkmex-com/openapi/gkmex-com-health-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gkmex Cranes Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Gkmex Cranes exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gkmex Cranes
provider_slug: gkmex-com
slug: gkmex-com-agentic-access
source_filename: gkmex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gkmex-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cranes\n  method: get\n  operationId: listCranes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cranes/{id}\n  method: get\n  operationId: getCrane\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gkmex-com/agentic-access/gkmex-com-agentic-access.yml
summary_line: 3 operations
tags:
- Cranes
- Used Equipment
- Heavy Machinery
- International Trade
- Financing
---
