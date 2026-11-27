---
acting_count: 63
action_class_counts:
  acting: 63
  connected: 84
api_specs:
- filename: kraken-asyncapi.yml
  format: yaml
  label: Kraken Spot WebSocket API v2
  slug: kraken-spot-websocket-api-v2
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/kraken/asyncapi/kraken-asyncapi.yml
- filename: kraken-earn-api-openapi.yml
  format: yaml
  label: Kraken Earn API
  slug: kraken-earn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-earn-api-openapi.yml
- filename: kraken-account-api-openapi.yml
  format: yaml
  label: Kraken Account API
  slug: kraken-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-account-api-openapi.yml
- filename: kraken-account-data-api-openapi.yml
  format: yaml
  label: Kraken Account Data API
  slug: kraken-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-account-data-api-openapi.yml
- filename: kraken-auth-api-openapi.yml
  format: yaml
  label: Kraken Auth API
  slug: kraken-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-auth-api-openapi.yml
- filename: kraken-charts-api-openapi.yml
  format: yaml
  label: Kraken Charts API
  slug: kraken-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-charts-api-openapi.yml
- filename: kraken-earn-api-openapi.yml
  format: yaml
  label: Kraken Earn API
  slug: kraken-earn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-earn-api-openapi.yml
- filename: kraken-funding-api-openapi.yml
  format: yaml
  label: Kraken Funding API
  slug: kraken-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-funding-api-openapi.yml
- filename: kraken-history-api-openapi.yml
  format: yaml
  label: Kraken History API
  slug: kraken-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-history-api-openapi.yml
- filename: kraken-market-data-api-openapi.yml
  format: yaml
  label: Kraken Market Data API
  slug: kraken-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-market-data-api-openapi.yml
- filename: kraken-subaccounts-api-openapi.yml
  format: yaml
  label: Kraken Subaccounts API
  slug: kraken-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-subaccounts-api-openapi.yml
- filename: kraken-trading-api-openapi.yml
  format: yaml
  label: Kraken Trading API
  slug: kraken-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-trading-api-openapi.yml
- filename: kraken-transfers-api-openapi.yml
  format: yaml
  label: Kraken Transfers API
  slug: kraken-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-transfers-api-openapi.yml
- filename: kraken-websocket-api-openapi.yml
  format: yaml
  label: Kraken WebSocket API
  slug: kraken-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-websocket-api-openapi.yml
- filename: kraken-funding-beta-api-openapi.yml
  format: yaml
  label: Kraken Funding Beta API
  slug: kraken-funding-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-funding-beta-api-openapi.yml
- filename: kraken-transparency-api-openapi.yml
  format: yaml
  label: Kraken Transparency API
  slug: kraken-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-transparency-api-openapi.yml
consequence_counts:
  physical: 45
  read: 84
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kraken Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/AccountTransfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/AddOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/AddOrderBatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/AmendOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/CancelAll
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/CancelAllOrdersAfter
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/CancelOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/CancelOrderBatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/ClosedOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/DepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/DepositMethods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/DepositStatus
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/EditOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/OpenOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/TradeBalance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/TradeVolume
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/WalletTransfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/Withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /0/private/WithdrawCancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /batchorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelallorders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelallordersafter
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /editorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /funding/v1/deposit/address
operation_count: 147
overview: 'Kraken exposes 147 API operations that an AI agent could call, of which 63 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 84 read, 18 write, and 45 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kraken
provider_slug: kraken
slug: kraken-agentic-access
source_filename: kraken-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kraken-account-api-openapi.yml, openapi/kraken-account-data-api-openapi.yml,\n  openapi/kraken-auth-api-openapi.yml, openapi/kraken-charts-api-openapi.yml, openapi/kraken-earn-api-openapi.yml,\n  openapi/kraken-funding-api-openapi.yml, openapi/kraken-funding-beta-api-openapi.yml, openapi/kraken-history-api-openapi.yml,\n  openapi/kraken-market-data-api-openapi.yml, openapi/kraken-subaccounts-api-openapi.yml, openapi/kraken-trading-api-openapi.yml,\n  openapi/kraken-transfers-api-openapi.yml, openapi/kraken-transparency-api-openapi.yml, openapi/kraken-websocket-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 147\n  by_action_class:\n    connected: 84\n    acting: 63\n\
  \  by_consequence:\n    read: 84\n    physical: 45\n    write: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openpositions\n  method: get\n  operationId: getOpenPositionsFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openorders\n  method: get\n  operationId: getOpenOrdersFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fills\n  method: get\n  operationId: getFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications\n  method:\
  \ get\n  operationId: getNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Balance\n  method: post\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/BalanceEx\n  method: post\n  operationId: getExtendedBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/CreditLines\n  method: post\n  operationId: getCreditLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/TradeBalance\n  method: post\n  operationId: getTradeBalance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/OpenOrders\n  method: post\n  operationId: getOpenOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/ClosedOrders\n  method: post\n  operationId: getClosedOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/QueryOrders\n  method: post\n  operationId: getOrdersInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/OrderAmends\n  method: post\n  operationId: getOrderAmends\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/TradesHistory\n  method: post\n  operationId: getTradeHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/QueryTrades\n  method: post\n  operationId: getTradesInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/OpenPositions\n  method: post\n  operationId: getOpenPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /private/Ledgers\n  method: post\n  operationId: getLedgers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/QueryLedgers\n  method: post\n  operationId: getLedgersInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/TradeVolume\n  method: post\n  operationId: getTradeVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/AddExport\n  method: post\n  operationId: addExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/ExportStatus\n  method: post\n  operationId: exportStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/RetrieveExport\n  method: post\n  operationId: retrieveExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/RemoveExport\n  method: post\n  operationId: removeExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /private/GetApiKeyInfo\n  method: post\n  operationId: getApiKeyInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/ListWalletAccounts\n  method: post\n  operationId: listWalletAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/Balance\n  method: post\n  operationId: post0PrivateBalance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/BalanceEx\n  method: post\n  operationId: post0PrivateBalanceEx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/TradeBalance\n  method: post\n  operationId: post0PrivateTradeBalance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/OpenOrders\n  method: post\n  operationId: post0PrivateOpenOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /0/private/ClosedOrders\n  method: post\n  operationId: post0PrivateClosedOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/QueryOrders\n  method: post\n  operationId: queryOrdersInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/TradesHistory\n  method: post\n  operationId: getTradesHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/QueryTrades\n  method: post\n  operationId: queryTradesInfo\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/OpenPositions\n  method: post\n  operationId: post0PrivateOpenPositions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/Ledgers\n  method: post\n  operationId: post0PrivateLedgers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/QueryLedgers\n  method: post\n  operationId: queryLedgers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/TradeVolume\n  method: post\n  operationId: post0PrivateTradeVolume\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apikey/v3\n  method: get\n  operationId: checkApiKeyV3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/{tickSize}/{symbol}/{interval}\n  method: get\n  operationId: getChartCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Earn/Allocate\n  method: post\n  operationId: allocateStrategy\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/Earn/Deallocate\n  method: post\n  operationId: deallocateStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/Earn/AllocateStatus\n  method: post\n  operationId: getAllocateStrategyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Earn/DeallocateStatus\n  method: post\n  operationId: getDeallocateStrategyStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Earn/Strategies\n  method: post\n  operationId: listStrategies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Earn/Allocations\n  method: post\n  operationId: listAllocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/Earn/Allocate\n  method: post\n  operationId: allocateEarnFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/Earn/Deallocate\n  method: post\n  operationId:\
  \ deallocateEarnFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/Earn/AllocateStatus\n  method: post\n  operationId: getEarnAllocateStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/Earn/DeallocateStatus\n  method: post\n  operationId: getEarnDeallocateStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/Earn/Strategies\n  method: post\n  operationId: listEarnStrategies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /0/private/Earn/Allocations\n  method: post\n  operationId: listEarnAllocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/DepositMethods\n  method: post\n  operationId: getDepositMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/DepositAddresses\n  method: post\n  operationId: getDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/DepositStatus\n  method: post\n  operationId: getStatusRecentDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/WithdrawMethods\n  method: post\n  operationId: getWithdrawalMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/WithdrawAddresses\n  method: post\n  operationId: getWithdrawalAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/WithdrawInfo\n  method: post\n  operationId: getWithdrawalInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /private/Withdraw\n  method: post\n  operationId: withdrawFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/WithdrawStatus\n  method: post\n  operationId: getStatusRecentWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/WithdrawCancel\n  method: post\n  operationId: cancelWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/WalletTransfer\n  method: post\n  operationId: walletTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/DepositMethods\n  method: post\n  operationId: post0PrivateDepositMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/DepositAddresses\n  method: post\n  operationId: post0PrivateDepositAddresses\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/DepositStatus\n  method: post\n  operationId: getDepositStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/WithdrawInfo\n  method: post\n  operationId: getWithdrawalInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/Withdraw\n\
  \  method: post\n  operationId: post0PrivateWithdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/WithdrawStatus\n  method: post\n  operationId: getWithdrawalStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/private/WithdrawCancel\n  method: post\n  operationId: post0PrivateWithdrawCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /0/private/WalletTransfer\n  method: post\n  operationId: post0PrivateWalletTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/fees/{method_id}\n  method: get\n  operationId: calculateFundingFeesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/deposit/address\n  method: put\n  operationId: claimFundingDepositAddressV1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/addresses\n  method: get\n  operationId: listFundingAddressesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/addresses\n  method: post\n  operationId: createFundingAddressV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/withdrawals\n  method: get\n  operationId: listFundingWithdrawalsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/withdrawals\n  method:\
  \ post\n  operationId: createFundingWithdrawalV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/addresses/{id}\n  method: put\n  operationId: updateFundingAddressV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/addresses/{id}\n  method: delete\n  operationId: deleteFundingAddressV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /funding/v1/assets/{direction}\n  method: get\n  operationId: listFundingAssetsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v2/deposit/addresses\n  method: get\n  operationId: listFundingClaimedAddressesV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/limits/deposit/{asset_class}/{asset}\n  method: get\n  operationId: listFundingDepositLimitsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/deposits\n  method: get\n  operationId: listFundingDepositsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /funding/v1/methods/{direction}\n  method: get\n  operationId: listFundingMethodsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/networks\n  method: get\n  operationId: listFundingNetworksV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/v1/limits/withdrawal/{asset_class}/{asset}\n  method: get\n  operationId: listFundingWithdrawalLimitsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /historicalorders\n  method: get\n  operationId: getHistoricalOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /historicalexecutions\n  method: get\n  operationId: getHistoricalExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /historicaltriggers\n  method: get\n  operationId: getHistoricalTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountlog\n  method: get\n  operationId: getAccountLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Time\n  method: get\n  operationId: getServerTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/SystemStatus\n  method: get\n  operationId: getSystemStatus\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/MaintenanceSchedule\n  method: get\n  operationId: getMaintenanceSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Assets\n  method: get\n  operationId: getAssetInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/AssetPairs\n  method: get\n  operationId: getTradableAssetPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Ticker\n  method: get\n  operationId: getTickerInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /public/OHLC\n  method: get\n  operationId: getOHLCData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Depth\n  method: get\n  operationId: getOrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/Level3\n  method: post\n  operationId: getLevel3OrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/GroupedBook\n  method: get\n  operationId: getGroupedOrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Trades\n  method: get\n  operationId: getRecentTrades\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/Spread\n  method: get\n  operationId: getRecentSpreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instruments\n  method: get\n  operationId: getInstruments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instruments/status\n  method: get\n  operationId: getInstrumentsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n  method: get\n  operationId: getTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}\n  method: get\n  operationId:\
  \ getTickerForSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderbook\n  method: get\n  operationId: getOrderBookFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: getMarketHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/Time\n  method: get\n  operationId: get0PublicTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/SystemStatus\n  method: get\n  operationId: get0PublicSystemStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /0/public/Assets\n  method: get\n  operationId: get0PublicAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/AssetPairs\n  method: get\n  operationId: get0PublicAssetPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/Ticker\n  method: get\n  operationId: get0PublicTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/OHLC\n  method: get\n  operationId: get0PublicOHLC\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/Depth\n  method: get\n  operationId: get0PublicDepth\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/Trades\n  method: get\n  operationId: get0PublicTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /0/public/Spread\n  method: get\n  operationId: get0PublicSpread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /private/CreateSubaccount\n  method: post\n  operationId: createSubaccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /private/AccountTransfer\n  method: post\n  operationId: accountTransfer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /0/private/CreateSubaccount\n  method: post\n  operationId: post0PrivateCreateSubaccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (42 KB total) ---\n# Full source: https://artifacts.apis.io/kraken/agentic-access/kraken-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/kraken/agentic-access/kraken-agentic-access.yml
summary_line: 147 operations · 63 acting
tags:
- Kraken
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Spot Trading
- Futures
- Derivatives
- Staking
- Earn
- NFT
- WebSocket
- FIX
- Custody
- OTC
- Prime Brokerage
- Embed
- OAuth
- Public APIs
- Real-Time
- Authentication
---
