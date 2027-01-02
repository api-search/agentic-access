---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: wakinggames-games-a2a-api-openapi.yml
  format: yaml
  label: Waking Games Zoo A2a API
  slug: wakinggames-games-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-a2a-api-openapi.yml
- filename: wakinggames-games-breed-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Breed API
  slug: wakinggames-games-breed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-breed-api-openapi.yml
- filename: wakinggames-games-creatures-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Creatures API
  slug: wakinggames-games-creatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-creatures-api-openapi.yml
- filename: wakinggames-games-duels-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Duels API
  slug: wakinggames-games-duels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-duels-api-openapi.yml
- filename: wakinggames-games-hatch-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Hatch API
  slug: wakinggames-games-hatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-hatch-api-openapi.yml
- filename: wakinggames-games-health-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Health API
  slug: wakinggames-games-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-health-api-openapi.yml
- filename: wakinggames-games-leaderboard-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Leaderboard API
  slug: wakinggames-games-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-leaderboard-api-openapi.yml
- filename: wakinggames-games-mcp-api-openapi.yml
  format: yaml
  label: Waking Games Zoo MCP API
  slug: wakinggames-games-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-mcp-api-openapi.yml
- filename: wakinggames-games-og-svg-api-openapi.yml
  format: yaml
  label: Waking Games Zoo Og.svg API
  slug: wakinggames-games-og-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-og-svg-api-openapi.yml
- filename: wakinggames-games-x402-api-openapi.yml
  format: yaml
  label: Waking Games Zoo X402 API
  slug: wakinggames-games-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakinggames-games/openapi/wakinggames-games-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Waking Games Zoo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 15
overview: 'Waking Games Zoo exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Waking Games Zoo
provider_slug: wakinggames-games
slug: wakinggames-games-agentic-access
source_filename: wakinggames-games-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wakinggames-games-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 7\n    acting: 8\n  by_consequence:\n    read: 7\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hatch\n  method: post\n  operationId: hatchStarterEgg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/creatures\n  method: get\n  operationId: listCreatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/creatures/{id}\n  method: get\n  operationId: getCreature\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/creatures/{id}/train\n  method: post\n  operationId: trainCreature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/duels\n  method: get\n  operationId: listDuels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/duels\n  method: post\n  operationId: runExhibitionDuel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/breed\n  method: post\n  operationId: breedStarter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/x402/duel\n  method: post\n  operationId: runPaidDuel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/breed\n  method: post\n  operationId: breedPaid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: getMcpServerInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: postA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /og.svg\n  method: get\n  operationId: getOgCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wakinggames-games/agentic-access/wakinggames-games-agentic-access.yml
summary_line: 15 operations · 8 acting
tags:
- Company
- Games
- MCP
- A2A
- x402
- Agents
- Payments
---
