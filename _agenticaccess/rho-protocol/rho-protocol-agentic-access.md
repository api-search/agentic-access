---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 19
api_specs:
- filename: rho-protocol-market-data-api-openapi.yml
  format: yaml
  label: Rho Protocol Market Data API
  slug: rho-protocol-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-market-data-api-openapi.yml
- filename: rho-protocol-stats-api-openapi.yml
  format: yaml
  label: Rho Protocol Stats API
  slug: rho-protocol-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-stats-api-openapi.yml
- filename: rho-protocol-trading-api-openapi.yml
  format: yaml
  label: Rho Protocol Trading API
  slug: rho-protocol-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-trading-api-openapi.yml
- filename: rho-protocol-user-data-api-openapi.yml
  format: yaml
  label: Rho Protocol User Data API
  slug: rho-protocol-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rho-protocol/openapi/rho-protocol-user-data-api-openapi.yml
consequence_counts:
  physical: 3
  read: 19
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rho Protocol Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/cancel-all
operation_count: 23
overview: 'Rho Protocol exposes 23 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 1 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rho Protocol
provider_slug: rho-protocol
slug: rho-protocol-agentic-access
source_filename: rho-protocol-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/rho-protocol-market-data-api-openapi.yml, openapi/rho-protocol-stats-api-openapi.yml,\n  openapi/rho-protocol-trading-api-openapi.yml, openapi/rho-protocol-user-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 19\n    acting: 4\n  by_consequence:\n    read: 19\n    physical: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /exchange/info\n  method: get\n  operationId: getExchangeInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{marketId}/floating-rate-candles\n  method: get\n  operationId:\
  \ getMarketsByMarketIdFloatingRateCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols/{symbol}/candles\n  method: get\n  operationId: getSymbolsBySymbolCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols/{symbol}/order-book\n  method: get\n  operationId: getSymbolsBySymbolOrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols/{symbol}/trades\n  method: get\n  operationId: getSymbolsBySymbolTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n  method: get\n  operationId: getTickers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}\n  method: get\n  operationId: getTickersBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/volume\n  method: get\n  operationId: getStatsVolume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: postOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/cancel\n  method: post\n  operationId: postOrdersCancel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/cancel-all\n  method: post\n  operationId: postOrdersCancelAll\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /margin-accounts\n  method: get\n  operationId: getMarginAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /margin-accounts/{marginAccount}\n\
  \  method: get\n  operationId: getMarginAccountsByMarginAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /margin-accounts/{marginAccount}/candles\n  method: get\n  operationId: getMarginAccountsByMarginAccountCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/account\n  method: get\n  operationId: getUsersAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/account/candles\n  method: get\n  operationId: getUsersAccountCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/balances\n  method: get\n  operationId: getUsersBalances\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/balances/withdrawable\n  method: get\n  operationId: getUsersBalancesWithdrawable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/orders\n  method: get\n  operationId: getUsersOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/positions\n  method: get\n  operationId: getUsersPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/trades\n  method: get\n  operationId: getUsersTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /users/transfers\n  method: get\n  operationId: getUsersTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/withdrawals\n  method: post\n  operationId: postUsersWithdrawals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rho-protocol/agentic-access/rho-protocol-agentic-access.yml
summary_line: 23 operations · 4 acting
tags:
- Company
- Trading
- DeFi
- Derivatives
- Capital Markets
- Blockchain
- Market Data
- WebSocket
- MCP
- Real-Time
---
