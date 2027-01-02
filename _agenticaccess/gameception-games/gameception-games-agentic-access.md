---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: gameception-games-health-api-openapi.yml
  format: yaml
  label: Gameception.games Health API
  slug: gameception-games-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-health-api-openapi.yml
- filename: gameception-games-x402-api-openapi.yml
  format: yaml
  label: Gameception.games X402 API
  slug: gameception-games-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-x402-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gameception.games Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Gameception.games exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gameception.games
provider_slug: gameception-games
slug: gameception-games-agentic-access
source_filename: gameception-games-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/gameception-games-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/games\n  method: get\n  operationId: listMetaGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/game/meta-allocator\n  method:\
  \ post\n  operationId: gameception_meta_allocator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/wave0-proxy\n  method: post\n  operationId: gameception_wave0_eval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/qwencoin-proxy\n  method: post\n  operationId: gameception_qwencoin_eval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/combo-quote\n  method: post\n  operationId: gameception_combo_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gameception-games/agentic-access/gameception-games-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- Games
- Blockchain
- Solana
- x402
- MCP
- A2A
- DeFi
- Agents
---
