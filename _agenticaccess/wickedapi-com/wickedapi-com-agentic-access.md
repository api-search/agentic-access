---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 38
api_specs:
- filename: wickedapi-com-ai-signals-api-openapi.yml
  format: yaml
  label: WickedAPI AI Signals API
  slug: wickedapi-com-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-ai-signals-api-openapi.yml
- filename: wickedapi-com-crypto-news-api-openapi.yml
  format: yaml
  label: WickedAPI Crypto News API
  slug: wickedapi-com-crypto-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-crypto-news-api-openapi.yml
- filename: wickedapi-com-defi-macro-data-api-openapi.yml
  format: yaml
  label: WickedAPI DeFi & Macro Data API
  slug: wickedapi-com-defi-macro-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-defi-macro-data-api-openapi.yml
- filename: wickedapi-com-derivatives-flow-api-openapi.yml
  format: yaml
  label: WickedAPI Derivatives & Flow API
  slug: wickedapi-com-derivatives-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-derivatives-flow-api-openapi.yml
- filename: wickedapi-com-earnings-calendar-api-openapi.yml
  format: yaml
  label: WickedAPI Earnings Calendar API
  slug: wickedapi-com-earnings-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-earnings-calendar-api-openapi.yml
- filename: wickedapi-com-keys-api-openapi.yml
  format: yaml
  label: WickedAPI Keys API
  slug: wickedapi-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-keys-api-openapi.yml
- filename: wickedapi-com-liquidations-api-openapi.yml
  format: yaml
  label: WickedAPI Liquidations API
  slug: wickedapi-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-liquidations-api-openapi.yml
- filename: wickedapi-com-markets-macro-api-openapi.yml
  format: yaml
  label: WickedAPI Markets & Macro API
  slug: wickedapi-com-markets-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-markets-macro-api-openapi.yml
- filename: wickedapi-com-meta-api-openapi.yml
  format: yaml
  label: WickedAPI Meta API
  slug: wickedapi-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-meta-api-openapi.yml
- filename: wickedapi-com-on-chain-api-openapi.yml
  format: yaml
  label: WickedAPI On Chain API
  slug: wickedapi-com-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-on-chain-api-openapi.yml
- filename: wickedapi-com-polymarket-api-openapi.yml
  format: yaml
  label: WickedAPI Polymarket API
  slug: wickedapi-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-polymarket-api-openapi.yml
- filename: wickedapi-com-price-indicators-api-openapi.yml
  format: yaml
  label: WickedAPI Price & Indicators API
  slug: wickedapi-com-price-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-price-indicators-api-openapi.yml
- filename: wickedapi-com-verdict-api-openapi.yml
  format: yaml
  label: WickedAPI Verdict API
  slug: wickedapi-com-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-verdict-api-openapi.yml
- filename: wickedapi-com-wallet-portfolio-api-openapi.yml
  format: yaml
  label: WickedAPI Wallet Portfolio API
  slug: wickedapi-com-wallet-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-wallet-portfolio-api-openapi.yml
- filename: wickedapi-com-web-search-api-openapi.yml
  format: yaml
  label: WickedAPI Web Search API
  slug: wickedapi-com-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wickedapi-com/openapi/wickedapi-com-web-search-api-openapi.yml
consequence_counts:
  physical: 1
  read: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WickedAPI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/keys
operation_count: 39
overview: 'WickedAPI exposes 39 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WickedAPI
provider_slug: wickedapi-com
slug: wickedapi-com-agentic-access
source_filename: wickedapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/api.wickedapi.com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 38\n    acting: 1\n  by_consequence:\n    read: 38\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_v1_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kalshi-probability\n  method:\
  \ get\n  operationId: get_v1_kalshi_probability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kalshi-market\n  method: get\n  operationId: get_v1_kalshi_market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funding-oi\n  method: get\n  operationId: get_v1_funding_oi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/long-short-ratio\n  method: get\n  operationId: get_v1_long_short_ratio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orderbook\n  method: get\n  operationId: get_v1_orderbook\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/basis\n  method: get\n  operationId: get_v1_basis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hyperliquid\n  method: get\n  operationId: get_v1_hyperliquid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/volatility\n  method: get\n  operationId: get_v1_volatility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sentiment\n  method: get\n  operationId: get_v1_sentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi-tvl\n  method: get\n  operationId: get_v1_defi_tvl\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price\n  method: get\n  operationId: get_v1_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ohlcv\n  method: get\n  operationId: get_v1_ohlcv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/atr\n  method: get\n  operationId: get_v1_atr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates\n  method: get\n  operationId: get_v1_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-clock\n\
  \  method: get\n  operationId: get_v1_market_clock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-overview\n  method: get\n  operationId: get_v1_market_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas\n  method: get\n  operationId: get_v1_gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fvg\n  method: get\n  operationId: get_v1_fvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/liquidity-levels\n  method: get\n  operationId: get_v1_liquidity_levels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/macro-calendar\n  method: get\n  operationId: get_v1_macro_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earnings-calendar\n  method: get\n  operationId: get_v1_earnings_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet-portfolio\n  method: get\n  operationId: get_v1_wallet_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/message\n  method: get\n  operationId: get_v1_keys_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method:\
  \ post\n  operationId: post_v1_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/self\n  method: get\n  operationId: get_v1_keys_self\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdict\n  method: get\n  operationId: get_v1_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/momentum-score\n  method: get\n  operationId: get_v1_momentum_score\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/chain-balance\n  method: get\n  operationId: get_v1_chain_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-token-balance\n  method: get\n  operationId: get_v1_chain_token_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-nonce\n  method: get\n  operationId: get_v1_chain_nonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-block\n  method: get\n  operationId: get_v1_chain_block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-ens\n  method: get\n  operationId: get_v1_chain_ens\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain-tx\n  method: get\n  operationId: get_v1_chain_tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket\n  method: get\n  operationId: get_v1_polymarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/web-search\n  method: get\n  operationId: get_v1_web_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crypto-news\n  method: get\n  operationId: get_v1_crypto_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/liquidations\n  method: get\n  operationId: get_v1_liquidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wickedapi-com/agentic-access/wickedapi-com-agentic-access.yml
summary_line: 39 operations · 1 acting
tags:
- Autonomous Agents
- Market Data
- Token Safety
- Identity Verification
- Reputation
---
