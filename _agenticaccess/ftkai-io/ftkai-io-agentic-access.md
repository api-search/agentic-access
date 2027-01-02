---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: ftkai-io-bundle-api-openapi.yml
  format: yaml
  label: FTK Bundle API
  slug: ftkai-io-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-bundle-api-openapi.yml
- filename: ftkai-io-funding-api-openapi.yml
  format: yaml
  label: FTK Funding API
  slug: ftkai-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-funding-api-openapi.yml
- filename: ftkai-io-payguard-api-openapi.yml
  format: yaml
  label: FTK Payguard API
  slug: ftkai-io-payguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-payguard-api-openapi.yml
- filename: ftkai-io-polymarket-api-openapi.yml
  format: yaml
  label: FTK Polymarket API
  slug: ftkai-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-polymarket-api-openapi.yml
- filename: ftkai-io-spreads-api-openapi.yml
  format: yaml
  label: FTK Spreads API
  slug: ftkai-io-spreads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ftkai-io/openapi/ftkai-io-spreads-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FTK Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'FTK exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FTK
provider_slug: ftkai-io
slug: ftkai-io-agentic-access
source_filename: ftkai-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ftkai-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/bundle\n  method: get\n  operationId: v1_bundle_v1_bundle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funding\n  method: get\n  operationId: v1_funding_v1_funding_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spreads\n  method:\
  \ get\n  operationId: v1_spreads_v1_spreads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/wallet\n  method: get\n  operationId: v1_pm_wallet_v1_polymarket_wallet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/leaderboard\n  method: get\n  operationId: v1_pm_leaderboard_v1_polymarket_leaderboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/btc-edge\n  method: get\n  operationId: v1_pm_btc_edge_v1_polymarket_btc_edge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket/gpu-rental\n  method: get\n\
  \  operationId: v1_pm_gpu_rental_v1_polymarket_gpu_rental_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payguard/preflight\n  method: post\n  operationId: v1_payguard_preflight_v1_payguard_preflight_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ftkai-io/agentic-access/ftkai-io-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- Cryptocurrency
- Market Data
- Prediction Markets
- x402
- MCP
- AI Agents
- DeFi
- Quantitative Trading
- AI Trading
- Derivatives
- Non-Custodial Vaults
- Ethereum
- Institutional LPs
---
