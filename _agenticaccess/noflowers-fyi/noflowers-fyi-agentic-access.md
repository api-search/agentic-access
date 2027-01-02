---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: noflowers-fyi-carry-json-api-openapi.yml
  format: yaml
  label: No Flowers Carry.json API
  slug: noflowers-fyi-carry-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-carry-json-api-openapi.yml
- filename: noflowers-fyi-funnel-api-openapi.yml
  format: yaml
  label: No Flowers Funnel API
  slug: noflowers-fyi-funnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-funnel-api-openapi.yml
- filename: noflowers-fyi-health-api-openapi.yml
  format: yaml
  label: No Flowers Health API
  slug: noflowers-fyi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-health-api-openapi.yml
- filename: noflowers-fyi-holosol-json-api-openapi.yml
  format: yaml
  label: No Flowers Holosol.json API
  slug: noflowers-fyi-holosol-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-holosol-json-api-openapi.yml
- filename: noflowers-fyi-live-json-api-openapi.yml
  format: yaml
  label: No Flowers Live.json API
  slug: noflowers-fyi-live-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-live-json-api-openapi.yml
- filename: noflowers-fyi-mcp-api-openapi.yml
  format: yaml
  label: No Flowers MCP API
  slug: noflowers-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-mcp-api-openapi.yml
- filename: noflowers-fyi-myield-json-api-openapi.yml
  format: yaml
  label: No Flowers Myield.json API
  slug: noflowers-fyi-myield-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-myield-json-api-openapi.yml
- filename: noflowers-fyi-x402-api-openapi.yml
  format: yaml
  label: No Flowers X402 API
  slug: noflowers-fyi-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noflowers-fyi/openapi/noflowers-fyi-x402-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: No Flowers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'No Flowers exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: No Flowers
provider_slug: noflowers-fyi
slug: noflowers-fyi-agentic-access
source_filename: noflowers-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/noflowers-fyi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/games\n  method: get\n  operationId: getNoflowersGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/funnel\n  method: get\n  operationId: fetchFunnelTelemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n\
  \  operationId: checkNoflowersHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/live.json\n  method: get\n  operationId: fetchLiveTelemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/carry.json\n  method: get\n  operationId: fetchCarrySnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/myield.json\n  method: get\n  operationId: fetchMyieldRadar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/holosol.json\n  method: get\n  operationId: fetchHolosolFleet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: getMcpMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/carry-mixtape\n  method: post\n  operationId: run_carry_mixtape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/myield\n\
  \  method: post\n  operationId: run_myield\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/fee-keeper\n  method: post\n  operationId: run_fee_keeper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/obsidian-arcade\n  method: post\n  operationId: run_obsidian_arcade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/x402/game/ngu-evm\n  method: post\n  operationId: run_ngu_evm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/kelly-allocator\n  method: post\n  operationId: run_kelly_allocator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/noflowers-fyi/agentic-access/noflowers-fyi-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Company
- Cryptocurrency
- DeFi
- x402
- MCP
- Payments
- Blockchain
- AI Agents
---
