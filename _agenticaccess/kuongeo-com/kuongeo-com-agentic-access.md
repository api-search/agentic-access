---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: kuongeo-com-answer-api-openapi.yml
  format: yaml
  label: KUON GEO Answer API
  slug: kuongeo-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-answer-api-openapi.yml
- filename: kuongeo-com-here-api-openapi.yml
  format: yaml
  label: KUON GEO Here API
  slug: kuongeo-com-here-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-here-api-openapi.yml
- filename: kuongeo-com-next-api-openapi.yml
  format: yaml
  label: KUON GEO Next API
  slug: kuongeo-com-next-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-next-api-openapi.yml
- filename: kuongeo-com-quakes-api-openapi.yml
  format: yaml
  label: KUON GEO Quakes API
  slug: kuongeo-com-quakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-quakes-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KUON GEO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'KUON GEO exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KUON GEO
provider_slug: kuongeo-com
slug: kuongeo-com-agentic-access
source_filename: kuongeo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/kuongeo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/answer\n  method: get\n  operationId: answer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/here\n  method: get\n  operationId: here\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quakes\n  method: get\n  operationId: quakes\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/next/answer\n  method: get\n  operationId: nextDepartures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/next/{region}/{place}\n  method: get\n  operationId: nextBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kuongeo-com/agentic-access/kuongeo-com-agentic-access.yml
summary_line: 5 operations
tags:
- GNSS
- RTK
- Positioning
- Mapping
- Open Data
- Company
---
