---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: pingaplace-com-answer-api-openapi.yml
  format: yaml
  label: Ping a Place Answer API
  slug: pingaplace-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-answer-api-openapi.yml
- filename: pingaplace-com-ask-api-openapi.yml
  format: yaml
  label: Ping a Place Ask API
  slug: pingaplace-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-ask-api-openapi.yml
- filename: pingaplace-com-compare-api-openapi.yml
  format: yaml
  label: Ping a Place Compare API
  slug: pingaplace-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-compare-api-openapi.yml
- filename: pingaplace-com-coverage-api-openapi.yml
  format: yaml
  label: Ping a Place Coverage API
  slug: pingaplace-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-coverage-api-openapi.yml
- filename: pingaplace-com-places-api-openapi.yml
  format: yaml
  label: Ping a Place Places API
  slug: pingaplace-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-places-api-openapi.yml
- filename: pingaplace-com-search-api-openapi.yml
  format: yaml
  label: Ping a Place Search API
  slug: pingaplace-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingaplace-com/openapi/pingaplace-com-search-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ping a Place Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Ping a Place exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ping a Place
provider_slug: pingaplace-com
slug: pingaplace-com-agentic-access
source_filename: pingaplace-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/pingaplace-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/compare\n  method: get\n  operationId: compare_bike_areas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: post\n  operationId: ask_place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  operationId: find_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: search_near_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places\n  method: get\n  operationId: list_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: check_coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answer\n  method: get\n  operationId: get_answer\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pingaplace-com/agentic-access/pingaplace-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Transit
- Bike Share
- Real-Time Data
- Mobility
- Location Data
- MCP
- Open Data
---
