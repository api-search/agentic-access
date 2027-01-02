---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: pnl-social-calls-api-openapi.yml
  format: yaml
  label: PNL Calls API
  slug: pnl-social-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-calls-api-openapi.yml
- filename: pnl-social-candles-api-openapi.yml
  format: yaml
  label: PNL Candles API
  slug: pnl-social-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-candles-api-openapi.yml
- filename: pnl-social-clans-api-openapi.yml
  format: yaml
  label: PNL Clans API
  slug: pnl-social-clans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-clans-api-openapi.yml
- filename: pnl-social-hyperliquid-api-openapi.yml
  format: yaml
  label: PNL Hyperliquid API
  slug: pnl-social-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-hyperliquid-api-openapi.yml
- filename: pnl-social-launches-api-openapi.yml
  format: yaml
  label: PNL Launches API
  slug: pnl-social-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launches-api-openapi.yml
- filename: pnl-social-launchpads-api-openapi.yml
  format: yaml
  label: PNL Launchpads API
  slug: pnl-social-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launchpads-api-openapi.yml
- filename: pnl-social-memecoins-api-openapi.yml
  format: yaml
  label: PNL Memecoins API
  slug: pnl-social-memecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-memecoins-api-openapi.yml
- filename: pnl-social-mindshare-api-openapi.yml
  format: yaml
  label: PNL Mindshare API
  slug: pnl-social-mindshare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-mindshare-api-openapi.yml
- filename: pnl-social-perps-api-openapi.yml
  format: yaml
  label: PNL Perps API
  slug: pnl-social-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-perps-api-openapi.yml
- filename: pnl-social-prices-api-openapi.yml
  format: yaml
  label: PNL Prices API
  slug: pnl-social-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-prices-api-openapi.yml
- filename: pnl-social-solana-api-openapi.yml
  format: yaml
  label: PNL Solana API
  slug: pnl-social-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-solana-api-openapi.yml
- filename: pnl-social-theses-api-openapi.yml
  format: yaml
  label: PNL Theses API
  slug: pnl-social-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-theses-api-openapi.yml
- filename: pnl-social-traders-api-openapi.yml
  format: yaml
  label: PNL Traders API
  slug: pnl-social-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-traders-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PNL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'PNL exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PNL
provider_slug: pnl-social
slug: pnl-social-agentic-access
source_filename: pnl-social-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/v1/hyperliquid/top-traders\n  method: get\n  operationId: hyperliquidTopTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/solana/top-traders\n  method: get\n  operationId: solanaTopTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/memecoins/trending\n\
  \  method: get\n  operationId: memecoinsTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/hyperliquid/market\n  method: get\n  operationId: hyperliquidMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/traders/{handle}\n  method: get\n  operationId: traderByHandle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/trader\n  method: get\n  operationId: traderByHandleQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/memecoins/hot\n  method: get\n  operationId: memecoinsHot\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/compare/traders\n  method: get\n  operationId: compareTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/leaderboards/world\n  method: get\n  operationId: worldTopTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/leaderboards/perps-ultra\n  method: get\n  operationId: perpsUltraTopTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/leaderboards/clans\n  method: get\n  operationId: clansBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /x402/v1/calls/feed\n  method: get\n  operationId: callsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/calls/mindshare\n  method: get\n  operationId: callsMindshare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/calls/theses\n  method: get\n  operationId: callsTheses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/moves/ranked-traders\n  method: get\n  operationId: rankedTraderMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/memecoins/token\n  method: get\n  operationId: memecoinToken\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/memecoins/history\n  method: get\n  operationId: memecoinHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/memecoins/candles\n  method: get\n  operationId: memecoinCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/solana/prices\n  method: get\n  operationId: solanaPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/solana/launch-pulse\n  method: get\n  operationId: solanaLaunchPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /x402/v1/market/platforms\n  method: get\n  operationId: marketPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/hyperliquid/quote\n  method: get\n  operationId: hyperliquidQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pnl-social/agentic-access/pnl-social-agentic-access.yml
summary_line: 22 operations
tags:
- Company
- Cryptocurrency
- Trading
- Onchain
- Data
---
