---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 58
api_specs:
- filename: copy-top-account-api-openapi.yml
  format: yaml
  label: copy.top Account API
  slug: copy-top-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-account-api-openapi.yml
- filename: copy-top-agent-api-openapi.yml
  format: yaml
  label: copy.top Agent API
  slug: copy-top-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-agent-api-openapi.yml
- filename: copy-top-coins-api-openapi.yml
  format: yaml
  label: copy.top Coins API
  slug: copy-top-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-coins-api-openapi.yml
- filename: copy-top-feed-api-openapi.yml
  format: yaml
  label: copy.top Feed API
  slug: copy-top-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-feed-api-openapi.yml
- filename: copy-top-hyperliquid-api-openapi.yml
  format: yaml
  label: copy.top Hyperliquid API
  slug: copy-top-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-hyperliquid-api-openapi.yml
- filename: copy-top-signals-api-openapi.yml
  format: yaml
  label: copy.top Signals API
  slug: copy-top-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-signals-api-openapi.yml
- filename: copy-top-traders-api-openapi.yml
  format: yaml
  label: copy.top Traders API
  slug: copy-top-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-traders-api-openapi.yml
consequence_counts:
  physical: 1
  read: 58
  safety-critical: 3
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: copy.top Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/hl_set_tpsl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agent/stop_copy
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/get_my_trades
operation_count: 79
overview: 'copy.top exposes 79 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 58 read, 17 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: copy.top
provider_slug: copy-top
slug: copy-top-agentic-access
source_filename: copy-top-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/copy-top-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 79\n  by_action_class:\n    connected: 58\n    acting: 21\n  by_consequence:\n    read: 58\n    write: 17\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /traders\n  method: get\n  operationId: listTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traders/{handle}\n\
  \  method: get\n  operationId: getTrader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traders/{handle}/backtest\n  method: get\n  operationId: backtestCopy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles\n  method: get\n  operationId: getTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getMyUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /coins/hot\n  method: get\n  operationId: listHotCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/index\n  method: get\n  operationId: getHotIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/flow\n  method: get\n  operationId: getMoneyFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/dex-paid\n  method: get\n  operationId: listDexPaid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/{chain}/{address}/holders\n  method: get\n  operationId: getCoinHolders\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/{chain}/{address}/candles\n  method: get\n  operationId: getCoinCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/{chain}/{address}\n  method: get\n  operationId: getCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trades\n  method: get\n  operationId: listTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId: listAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /theses\n  method: get\n  operationId:\
  \ listTheses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/traders\n  method: get\n  operationId: listHyperliquidTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/traders/{address}\n  method: get\n  operationId: getHyperliquidTrader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets\n  method: get\n  operationId: listHyperliquidMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}\n  method: get\n  operationId: getHyperliquidMarket\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/calls\n  method: get\n  operationId: listHyperliquidCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/candles\n  method: get\n  operationId: getHyperliquidCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/funding\n  method: get\n  operationId: getHyperliquidFunding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/history\n  method: get\n  operationId: getHyperliquidSignalHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}\n  method: get\n  operationId: getHyperliquidWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/orderbook\n  method: get\n  operationId: getHyperliquidOrderbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/trades\n  method: get\n  operationId: listHyperliquidMarketTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets\n  method: get\n  operationId: listHyperliquidWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}/orders\n  method: get\n  operationId: getHyperliquidOpenOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}/account\n  method: get\n  operationId: getHyperliquidAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}/ledger\n  method: get\n  operationId: getHyperliquidLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}/closed\n  method: get\n  operationId: getHyperliquidClosedTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /hyperliquid/wallets/{address}/history\n  method: get\n  operationId: getHyperliquidWalletHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/top-wallets\n  method: get\n  operationId: listTopHyperliquidWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/cvd\n  method: get\n  operationId: getHyperliquidCvd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/liquidations\n  method: get\n  operationId: getHyperliquidLiquidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/cohorts\n\
  \  method: get\n  operationId: getHyperliquidCohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/positioning-history\n  method: get\n  operationId: getHyperliquidPositioningHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/spot\n  method: get\n  operationId: listHyperliquidSpotMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/dexs\n  method: get\n  operationId: listHyperliquidDexs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/vaults/{address}\n  method: get\n  operationId: getHyperliquidVault\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/vaults\n  method: get\n  operationId: getHyperliquidHlp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/validators\n  method: get\n  operationId: listHyperliquidValidators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/markets/{coin}/margin\n  method: get\n  operationId: getHyperliquidMarginTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/positioning\n  method: get\n  operationId: getHyperliquidPositioning\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hyperliquid/liquidations/near\n  method: get\n  operationId: listHyperliquidNearLiquidation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /callouts\n  method: get\n  operationId: listCallouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /callers\n  method: get\n  operationId: listCallers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream\n  method: get\n  operationId: liveStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/history\n  method: get\n  operationId:\
  \ usage_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/rotate\n  method: post\n  operationId: rotate_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: delete\n  operationId: revoke_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /billing\n  method: get\n  operationId: billing\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/cancel\n  method: post\n  operationId: billing_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/plan\n  method: post\n  operationId: billing_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hyperliquid/info\n  method: post\n  operationId: hyperliquidInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hyperliquid/stream\n  method: get\n  operationId: hyperliquidStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/get_my_agent\n  method: post\n  operationId: agent_get_my_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/get_my_agent\n  method: get\n  operationId: agent_get_my_agent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/list_my_copies\n  method: post\n  operationId:\
  \ agent_list_my_copies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/list_my_copies\n  method: get\n  operationId: agent_list_my_copies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/get_my_positions\n  method: post\n  operationId: agent_get_my_positions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/get_my_positions\n  method: get\n  operationId: agent_get_my_positions_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/get_my_trades\n  method: post\n  operationId: agent_get_my_trades\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/get_my_trades\n  method: get\n  operationId: agent_get_my_trades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/create_copy\n  method: post\n  operationId: agent_create_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/update_copy\n  method: post\n  operationId: agent_update_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/pause_copy\n  method: post\n  operationId: agent_pause_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/resume_copy\n  method: post\n  operationId: agent_resume_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/stop_copy\n  method: post\n  operationId: agent_stop_copy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agent/sell_position\n  method: post\n  operationId: agent_sell_position\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/buy_token\n  method: post\n  operationId: agent_buy_token\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/hl_get_my_account\n  method: post\n  operationId: agent_hl_get_my_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/hl_get_my_account\n  method: get\n  operationId: agent_hl_get_my_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/hl_open_position\n  method: post\n  operationId: agent_hl_open_position\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/hl_close_position\n  method: post\n  operationId: agent_hl_close_position\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/hl_set_tpsl\n  method: post\n  operationId: agent_hl_set_tpsl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agent/request_live_trading\n\
  \  method: post\n  operationId: agent_request_live_trading\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/copy-top/agentic-access/copy-top-agentic-access.yml
summary_line: 79 operations · 21 acting · 3 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Copy Trading
- Trading Data
- Solana
- Hyperliquid
- Leaderboards
- MCP
- Blockchain
---
