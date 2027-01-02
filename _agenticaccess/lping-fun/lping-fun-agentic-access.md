---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 19
api_specs:
- filename: lping-fun-build-tx-api-openapi.yml
  format: yaml
  label: LP Gobbler Build Tx API
  slug: lping-fun-build-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-build-tx-api-openapi.yml
- filename: lping-fun-composing-md-api-openapi.yml
  format: yaml
  label: LP Gobbler COMPOSING.md API
  slug: lping-fun-composing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-composing-md-api-openapi.yml
- filename: lping-fun-game-api-openapi.yml
  format: yaml
  label: LP Gobbler Game API
  slug: lping-fun-game-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-game-api-openapi.yml
- filename: lping-fun-games-api-openapi.yml
  format: yaml
  label: LP Gobbler Games API
  slug: lping-fun-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-games-api-openapi.yml
- filename: lping-fun-holosol-claim-api-openapi.yml
  format: yaml
  label: LP Gobbler Holosol Claim API
  slug: lping-fun-holosol-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-holosol-claim-api-openapi.yml
- filename: lping-fun-llms-full-txt-api-openapi.yml
  format: yaml
  label: LP Gobbler Llms Full.txt API
  slug: lping-fun-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-llms-full-txt-api-openapi.yml
- filename: lping-fun-mcp-api-openapi.yml
  format: yaml
  label: LP Gobbler MCP API
  slug: lping-fun-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-mcp-api-openapi.yml
- filename: lping-fun-og-spec-md-api-openapi.yml
  format: yaml
  label: LP Gobbler OG SPEC.md API
  slug: lping-fun-og-spec-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-og-spec-md-api-openapi.yml
- filename: lping-fun-quote-api-openapi.yml
  format: yaml
  label: LP Gobbler Quote API
  slug: lping-fun-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-quote-api-openapi.yml
- filename: lping-fun-record-lock-api-openapi.yml
  format: yaml
  label: LP Gobbler Record Lock API
  slug: lping-fun-record-lock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-record-lock-api-openapi.yml
- filename: lping-fun-rpc-api-openapi.yml
  format: yaml
  label: LP Gobbler Rpc API
  slug: lping-fun-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-rpc-api-openapi.yml
- filename: lping-fun-state-api-openapi.yml
  format: yaml
  label: LP Gobbler State API
  slug: lping-fun-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-state-api-openapi.yml
- filename: lping-fun-swig-lping-wallet-mv3-zip-api-openapi.yml
  format: yaml
  label: LP Gobbler Swig Lping Wallet Mv3.zip API
  slug: lping-fun-swig-lping-wallet-mv3-zip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-swig-lping-wallet-mv3-zip-api-openapi.yml
- filename: lping-fun-telemetry-api-openapi.yml
  format: yaml
  label: LP Gobbler Telemetry API
  slug: lping-fun-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-telemetry-api-openapi.yml
- filename: lping-fun-well-known-api-openapi.yml
  format: yaml
  label: LP Gobbler .well Known API
  slug: lping-fun-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-well-known-api-openapi.yml
- filename: lping-fun-health-api-openapi.yml
  format: yaml
  label: LP Gobbler Health API
  slug: lping-fun-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-health-api-openapi.yml
- filename: lping-fun-llms-txt-api-openapi.yml
  format: yaml
  label: LP Gobbler Llms.txt API
  slug: lping-fun-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lping-fun/openapi/lping-fun-llms-txt-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LP Gobbler Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/rpc
operation_count: 28
overview: 'LP Gobbler exposes 28 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LP Gobbler
provider_slug: lping-fun
slug: lping-fun-agentic-access
source_filename: lping-fun-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/lping-fun-lp-gobbler-games-openapi.yml, openapi/lping-fun-savings-wallet-openapi.yml,\n  openapi/lping-fun-swap-and-lock-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 19\n    acting: 9\n  by_consequence:\n    read: 19\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/games\n  method: get\n  operationId: fetchVerifiableGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: checkWorkerHealth\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/telemetry\n  method: get\n  operationId: fetchGlobalTelemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/index\n  method: get\n  operationId: listGobblerConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/game/fee-gobbler\n  method: post\n  operationId: rankFeeGobblerPools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/lp-migrate-arb\n  method: post\n  operationId: analyzeLpMigrateArb\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/meteora-dlmm-range\n  method: post\n  operationId: computeMeteoraDlmmRange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/game/kelly-allocator\n  method: post\n  operationId: planKellyLpAllocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swig-lping-wallet-mv3.zip\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/state\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/build-tx\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/record-lock\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/holosol-claim\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rpc\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n     \
  \ exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /OG_SPEC.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /COMPOSING.md\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lping-fun/agentic-access/lping-fun-agentic-access.yml
summary_line: 28 operations · 9 acting
tags:
- Company
- Solana
- DeFi
- Liquidity Provision
- MCP
- x402
- Cryptocurrency
- Blockchain
- Agents
---
