---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: pogee-io-q-api-openapi.yml
  format: yaml
  label: POGEE Q API
  slug: pogee-io-q-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pogee-io/openapi/pogee-io-q-api-openapi.yml
- filename: pogee-io-q-json-api-openapi.yml
  format: yaml
  label: POGEE Q.json API
  slug: pogee-io-q-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pogee-io/openapi/pogee-io-q-json-api-openapi.yml
- filename: pogee-io-search-json-api-openapi.yml
  format: yaml
  label: POGEE Search.json API
  slug: pogee-io-search-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pogee-io/openapi/pogee-io-search-json-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: POGEE Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'POGEE exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: POGEE
provider_slug: pogee-io
slug: pogee-io-agentic-access
source_filename: pogee-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pogee-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /search.json\n  method: get\n  operationId: searchNumberQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/{slug}.json\n  method: get\n  operationId: getNumberQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q.json\n  method: get\n  operationId: listNumberQuestions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pogee-io/agentic-access/pogee-io-agentic-access.yml
summary_line: 3 operations
tags:
- Company
- Games
- Trivia
- Numbers
- Facts
- Open Data
- MCP
---
