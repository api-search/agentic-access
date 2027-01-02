---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 40
api_specs:
- filename: alphayou-net-products-api-openapi.yml
  format: yaml
  label: AlphaYou Products API
  slug: alphayou-net-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-products-api-openapi.yml
- filename: alphayou-net-traders-api-openapi.yml
  format: yaml
  label: AlphaYou Traders API
  slug: alphayou-net-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-traders-api-openapi.yml
- filename: alphayou-net-alphayou-api-openapi.yml
  format: yaml
  label: AlphaYou Alpha You API
  slug: alphayou-net-alphayou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphayou-net/openapi/alphayou-net-alphayou-api-openapi.yml
consequence_counts:
  read: 40
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AlphaYou Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'AlphaYou exposes 41 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AlphaYou
provider_slug: alphayou-net
slug: alphayou-net-agentic-access
source_filename: alphayou-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/alphayou-net-alphayou-api-openapi.yml, openapi/alphayou-net-products-api-openapi.yml,\n  openapi/alphayou-net-traders-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 40\n    acting: 1\n  by_consequence:\n    read: 40\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp\n  method: post\n  operationId: mcp_endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signals/alpha\n  method: get\n  operationId: alphayou_track_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals/recent\n  method: get\n  operationId: alphayou_calls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  operationId: alphayou_search_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funds\n  method: get\n  operationId: alphayou_funds\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{symbol}/disclosures\n  method: get\n  operationId: alphayou_company_disclosures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insiders/trades\n  method: get\n  operationId: alphayou_insider_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insiders/clusters\n  method: get\n  operationId: alphayou_insider_clusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: alphayou_recent_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/funds/{cik}/holdings\n  method: get\n  operationId: alphayou_fund_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funds/{cik}/changes\n  method: get\n  operationId: alphayou_fund_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{symbol}/holders\n  method: get\n  operationId: alphayou_ticker_holders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/top-traders\n  method: get\n  operationId: alphayou_top_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/wallets/positions\n\
  \  method: get\n  operationId: alphayou_hyperliquid_wallets_positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/traders\n  method: get\n  operationId: alphayou_hyperliquid_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/smart-money\n  method: get\n  operationId: alphayou_smart_money\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{ticker}/smart-money-overlap\n  method: get\n  operationId: alphayou_smart_money_overlap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{ticker}/fundamentals\n  method:\
  \ get\n  operationId: alphayou_stock_fundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{ticker}/financial-quality\n  method: get\n  operationId: alphayou_financial_quality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickers/{ticker}/earnings\n  method: get\n  operationId: alphayou_company_earnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/earnings/calendar\n  method: get\n  operationId: alphayou_earnings_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/macro\n  method: get\n  operationId: alphayou_macro_context\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/futures/{contract}/positioning\n  method: get\n  operationId: alphayou_futures_positioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/wallets/{address}/analysis\n  method: get\n  operationId: alphayou_hyperliquid_wallet_analysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/traders/compare\n  method: get\n  operationId: alphayou_hyperliquid_compare_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/activity\n  method: get\n  operationId: alphayou_hyperliquid_activity\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/positioning\n  method: get\n  operationId: alphayou_hyperliquid_positioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/market-state\n  method: get\n  operationId: alphayou_hyperliquid_market_state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hyperliquid/markets/resolve\n  method: get\n  operationId: alphayou_hyperliquid_resolve_market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funds/scoreboard\n  method: get\n  operationId: alphayou_fund_scoreboard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/baskets\n  method: get\n  operationId: listBaskets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vault\n  method: get\n  operationId: getVault\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/strategy-definitions\n  method: get\n  operationId: listStrategyDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders\n  method: get\n  operationId: listTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/traders/meta\n  method: get\n  operationId: getTraderMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders/{address}\n  method: get\n  operationId: getTrader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders/{address}/backtest\n  method: get\n  operationId: backtestTrader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders/positioning\n  method: get\n  operationId: getPositioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders/positioning/all\n  method: get\n  operationId: getPositioningAll\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traders/positions\n  method: get\n  operationId: getTraderPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alphayou-net/agentic-access/alphayou-net-agentic-access.yml
summary_line: 41 operations · 1 acting
tags:
- Finance
- Stock Research
- Trading Tools
- Market Analytics
- Alerts
- SEC Filings
- MCP
---
