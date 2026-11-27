---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 10
api_specs:
- filename: nonobench-com-compare-api-openapi.yml
  format: yaml
  label: Nonobench Compare API
  slug: nonobench-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-compare-api-openapi.yml
- filename: nonobench-com-families-api-openapi.yml
  format: yaml
  label: Nonobench Families API
  slug: nonobench-com-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-families-api-openapi.yml
- filename: nonobench-com-health-api-openapi.yml
  format: yaml
  label: Nonobench Health API
  slug: nonobench-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-health-api-openapi.yml
- filename: nonobench-com-leaderboard-api-openapi.yml
  format: yaml
  label: Nonobench Leaderboard API
  slug: nonobench-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-leaderboard-api-openapi.yml
- filename: nonobench-com-models-api-openapi.yml
  format: yaml
  label: Nonobench Models API
  slug: nonobench-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-models-api-openapi.yml
- filename: nonobench-com-providers-api-openapi.yml
  format: yaml
  label: Nonobench Providers API
  slug: nonobench-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-providers-api-openapi.yml
- filename: nonobench-com-puzzles-api-openapi.yml
  format: yaml
  label: Nonobench Puzzles API
  slug: nonobench-com-puzzles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-puzzles-api-openapi.yml
- filename: nonobench-com-runs-api-openapi.yml
  format: yaml
  label: Nonobench Runs API
  slug: nonobench-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-runs-api-openapi.yml
consequence_counts:
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nonobench Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Nonobench exposes 12 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nonobench
provider_slug: nonobench-com
slug: nonobench-com-agentic-access
source_filename: nonobench-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nonobench-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 10\n    acting: 2\n  by_consequence:\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/families\n\
  \  method: get\n  operationId: listFamilies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: post\n  operationId: compareModels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models/{model}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models/{model}/puzzles\n  method: get\n  operationId: getModelPuzzles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/puzzles\n\
  \  method: get\n  operationId: listPuzzles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/puzzles/{id}\n  method: get\n  operationId: getPuzzle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/puzzles/{id}/check\n  method: post\n  operationId: checkSolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/puzzles/{id}/results\n  method: get\n  operationId: getPuzzleResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nonobench-com/agentic-access/nonobench-com-agentic-access.yml
summary_line: 12 operations · 2 acting
tags:
- Artificial Intelligence
- Benchmarks
- LLM
- Nonogram
- Puzzle
---
