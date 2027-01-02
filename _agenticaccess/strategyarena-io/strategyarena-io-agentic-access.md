---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: strategyarena-io-bot-battle-api-openapi.yml
  format: yaml
  label: Strategy Arena Bot Battle API
  slug: strategyarena-io-bot-battle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-bot-battle-api-openapi.yml
- filename: strategyarena-io-docs-api-openapi.yml
  format: yaml
  label: Strategy Arena Docs API
  slug: strategyarena-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-docs-api-openapi.yml
- filename: strategyarena-io-leaderboard-api-openapi.yml
  format: yaml
  label: Strategy Arena Leaderboard API
  slug: strategyarena-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-leaderboard-api-openapi.yml
- filename: strategyarena-io-openapi-lite-json-api-openapi.yml
  format: yaml
  label: Strategy Arena Openapi Lite.json API
  slug: strategyarena-io-openapi-lite-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-openapi-lite-json-api-openapi.yml
- filename: strategyarena-io-oracle-api-openapi.yml
  format: yaml
  label: Strategy Arena Oracle API
  slug: strategyarena-io-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-oracle-api-openapi.yml
- filename: strategyarena-io-predictions-api-openapi.yml
  format: yaml
  label: Strategy Arena Predictions API
  slug: strategyarena-io-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-predictions-api-openapi.yml
- filename: strategyarena-io-register-api-openapi.yml
  format: yaml
  label: Strategy Arena Register API
  slug: strategyarena-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-register-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Strategy Arena Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Strategy Arena exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Strategy Arena
provider_slug: strategyarena-io
slug: strategyarena-io-agentic-access
source_filename: strategyarena-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/strategyarena-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/docs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/v1/oracle\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/predictions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bot-battle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi-lite.json\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/strategyarena-io/agentic-access/strategyarena-io-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Company
- Trading
- Backtesting
- Pine Script
- Finance
---
