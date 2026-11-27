---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: mindthegates-uk-crossings-api-openapi.yml
  format: yaml
  label: Mind the Gates Crossings API
  slug: mindthegates-uk-crossings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindthegates-uk/openapi/mindthegates-uk-crossings-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mind the Gates Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Mind the Gates exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mind the Gates
provider_slug: mindthegates-uk
slug: mindthegates-uk-agentic-access
source_filename: mindthegates-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mindthegates-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: api_search_api_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crossings\n  method: get\n  operationId: crossings_json_api_v1_crossings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/near\n  method:\
  \ get\n  operationId: api_near_api_v1_near_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/busiest\n  method: get\n  operationId: api_busiest_api_v1_busiest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: api_status_api_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crossing/{word}\n  method: get\n  operationId: api_crossing_api_v1_crossing__word__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mindthegates-uk/agentic-access/mindthegates-uk-agentic-access.yml
summary_line: 6 operations
tags:
- Transportation
- Rail
- Real-Time Data
- Open Data
- United Kingdom
- Safety
---
