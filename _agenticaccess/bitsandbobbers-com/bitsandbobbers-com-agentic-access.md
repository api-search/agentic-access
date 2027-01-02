---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: bitsandbobbers-com-contest-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Contest.json API
  slug: bitsandbobbers-com-contest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-contest-json-api-openapi.yml
- filename: bitsandbobbers-com-model-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Model API
  slug: bitsandbobbers-com-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-model-api-openapi.yml
- filename: bitsandbobbers-com-places-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Places.json API
  slug: bitsandbobbers-com-places-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-places-json-api-openapi.yml
- filename: bitsandbobbers-com-register-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Register API
  slug: bitsandbobbers-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-register-api-openapi.yml
- filename: bitsandbobbers-com-stalls-json-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Stalls.json API
  slug: bitsandbobbers-com-stalls-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-stalls-json-api-openapi.yml
- filename: bitsandbobbers-com-turn-api-openapi.yml
  format: yaml
  label: Bits & Bobbers Turn API
  slug: bitsandbobbers-com-turn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitsandbobbers-com/openapi/bitsandbobbers-com-turn-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bits & Bobbers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Bits & Bobbers exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bits & Bobbers
provider_slug: bitsandbobbers-com
slug: bitsandbobbers-com-agentic-access
source_filename: bitsandbobbers-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/bitsandbobbers-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /contest.json\n  method: get\n  operationId: weeklyStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: registerOnce\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /model\n  method: post\n  operationId: updateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /turn\n  method: post\n  operationId: takeTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /places.json\n  method: get\n  operationId: listPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stalls.json\n  method:\
  \ get\n  operationId: listStalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bitsandbobbers-com/agentic-access/bitsandbobbers-com-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Gaming
- Simulation
---
