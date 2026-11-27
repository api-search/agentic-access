---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 34
api_specs:
- filename: liquidagent-ai-liquid-agent-api-openapi.yml
  format: yaml
  label: Liquid Agent Liquid Agent API
  slug: liquidagent-ai-liquid-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidagent-ai/openapi/liquidagent-ai-liquid-agent-api-openapi.yml
- filename: liquidagent-ai-leads-api-openapi.yml
  format: yaml
  label: Liquid Agent Leads API
  slug: liquidagent-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidagent-ai/openapi/liquidagent-ai-leads-api-openapi.yml
- filename: liquidagent-ai-liquid-bridge-api-openapi.yml
  format: yaml
  label: Liquid Agent Liquid Bridge API
  slug: liquidagent-ai-liquid-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidagent-ai/openapi/liquidagent-ai-liquid-bridge-api-openapi.yml
- filename: liquidagent-ai-polymarket-api-openapi.yml
  format: yaml
  label: Liquid Agent Polymarket API
  slug: liquidagent-ai-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidagent-ai/openapi/liquidagent-ai-polymarket-api-openapi.yml
- filename: liquidagent-ai-shops-api-openapi.yml
  format: yaml
  label: Liquid Agent Shops API
  slug: liquidagent-ai-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidagent-ai/openapi/liquidagent-ai-shops-api-openapi.yml
consequence_counts:
  physical: 1
  read: 34
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Liquid Agent Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/create-vault
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send
operation_count: 43
overview: 'Liquid Agent exposes 43 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 7 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Liquid Agent
provider_slug: liquidagent-ai
slug: liquidagent-ai-agentic-access
source_filename: liquidagent-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/liquidagent-ai-leads-api-openapi.yml, openapi/liquidagent-ai-liquid-agent-api-openapi.yml,\n  openapi/liquidagent-ai-liquid-bridge-api-openapi.yml, openapi/liquidagent-ai-polymarket-api-openapi.yml,\n  openapi/liquidagent-ai-shops-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 34\n    acting: 9\n  by_consequence:\n    read: 34\n    safety-critical: 1\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/leads\n  method: get\n  operationId: getV1Leads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/leads/categories\n  method: get\n  operationId: getV1LeadsCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/count\n  method: get\n  operationId: getV1LeadsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/search\n  method: get\n  operationId: getV1LeadsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/lookup\n  method: get\n  operationId: getV1LeadsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/tech\n  method: get\n  operationId: getV1LeadsTech\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guide\n  method: get\n  operationId: get_v1_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/basket\n  method: get\n  operationId: get_v1_basket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vault/{address}\n  method: get\n  operationId: get_v1_vault_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance/{agent}\n  method: get\n  operationId: get_v1_balance_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote\n  method:\
  \ get\n  operationId: get_v1_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/create-vault\n  method: post\n  operationId: post_v1_create-vault\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/set-weights\n  method: post\n  operationId: post_v1_set-weights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/buy\n  method: post\n  operationId: post_v1_buy\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redeem\n  method: post\n  operationId: post_v1_redeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rebalance\n  method: post\n  operationId: post_v1_rebalance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/send\n  method: post\n  operationId:\
  \ post_v1_send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals\n  method: get\n  operationId: getV1Signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/publish\n  method: post\n  operationId: postV1Publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gas/solana\n  method: get\n  operationId: getV1GasSolana\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas/solana\n  method: post\n  operationId: postV1GasSolana\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gas\n  method: get\n  operationId: getV1Gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas\n  method: post\n  operationId: postV1Gas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/bridge\n  method: get\n  operationId: getV1Bridge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/quote\n  method: get\n  operationId: getV1BridgeQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/routes\n  method: get\n  operationId: getV1BridgeRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/status/{burnTx}\n  method: get\n  operationId: getV1BridgeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/referrer/{payer}\n  method: get\n  operationId: getV1BridgeReferrer\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/earnings/{referrer}\n  method: get\n  operationId: getV1BridgeEarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/balances/{address}\n  method: get\n  operationId: getV1BridgeBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/cctp/{txHash}\n  method: get\n  operationId: getV1BridgeCctp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bridge/proof\n  method: get\n  operationId: getV1BridgeProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/bridge/guide\n  method: get\n  operationId: getV1BridgeGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/btc-5m\n  method: get\n  operationId: getV1PolymarketBtc5m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/btc-15m\n  method: get\n  operationId: getV1PolymarketBtc15m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/eth-5m\n  method: get\n  operationId: getV1PolymarketEth5m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/eth-15m\n  method: get\n  operationId: getV1PolymarketEth15m\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/sol-5m\n  method: get\n  operationId: getV1PolymarketSol5m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/sol-15m\n  method: get\n  operationId: getV1PolymarketSol15m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/xrp-5m\n  method: get\n  operationId: getV1PolymarketXrp5m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/xrp-15m\n  method: get\n  operationId: getV1PolymarketXrp15m\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shop/mintandmarquee\n  method: get\n  operationId: getV1Shopmintandmarquee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shop/mintandmarquee/search\n  method: get\n  operationId: getV1ShopmintandmarqueeSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/liquidagent-ai/agentic-access/liquidagent-ai-agentic-access.yml
summary_line: 43 operations · 9 acting · 1 human-in-the-loop
tags:
- Tokenized Stocks
- DeFi
- Investing
- Agentic Commerce
- x402
- Stablecoins
- Account Abstraction
- Gas Sponsorship
- Base
- Solana
- AI Agents
- Agent-Native
- A2A
- Portfolio Management
- Market Data
---
