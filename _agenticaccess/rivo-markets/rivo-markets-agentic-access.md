---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 17
api_specs:
- filename: rivo-markets-backtest-api-openapi.yml
  format: yaml
  label: RivoMarkets Backtest API
  slug: rivo-markets-backtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-backtest-api-openapi.yml
- filename: rivo-markets-create-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Create Bot API
  slug: rivo-markets-create-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-create-bot-api-openapi.yml
- filename: rivo-markets-delete-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Delete Bot API
  slug: rivo-markets-delete-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-delete-bot-api-openapi.yml
- filename: rivo-markets-download-bot-trades-api-openapi.yml
  format: yaml
  label: RivoMarkets Download Bot Trades API
  slug: rivo-markets-download-bot-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-download-bot-trades-api-openapi.yml
- filename: rivo-markets-get-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Bot API
  slug: rivo-markets-get-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-bot-api-openapi.yml
- filename: rivo-markets-get-market-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Market API
  slug: rivo-markets-get-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-market-api-openapi.yml
- filename: rivo-markets-get-paper-account-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Paper Account API
  slug: rivo-markets-get-paper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-paper-account-api-openapi.yml
- filename: rivo-markets-get-trader-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Trader API
  slug: rivo-markets-get-trader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-trader-api-openapi.yml
- filename: rivo-markets-list-bots-api-openapi.yml
  format: yaml
  label: RivoMarkets List Bots API
  slug: rivo-markets-list-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-bots-api-openapi.yml
- filename: rivo-markets-list-markets-api-openapi.yml
  format: yaml
  label: RivoMarkets List Markets API
  slug: rivo-markets-list-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-markets-api-openapi.yml
- filename: rivo-markets-list-moves-api-openapi.yml
  format: yaml
  label: RivoMarkets List Moves API
  slug: rivo-markets-list-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-moves-api-openapi.yml
- filename: rivo-markets-list-positions-api-openapi.yml
  format: yaml
  label: RivoMarkets List Positions API
  slug: rivo-markets-list-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-positions-api-openapi.yml
- filename: rivo-markets-list-traders-api-openapi.yml
  format: yaml
  label: RivoMarkets List Traders API
  slug: rivo-markets-list-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-traders-api-openapi.yml
- filename: rivo-markets-list-trades-api-openapi.yml
  format: yaml
  label: RivoMarkets List Trades API
  slug: rivo-markets-list-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-trades-api-openapi.yml
- filename: rivo-markets-place-paper-order-api-openapi.yml
  format: yaml
  label: RivoMarkets Place Paper Order API
  slug: rivo-markets-place-paper-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-place-paper-order-api-openapi.yml
- filename: rivo-markets-preview-api-openapi.yml
  format: yaml
  label: RivoMarkets Preview API
  slug: rivo-markets-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-preview-api-openapi.yml
- filename: rivo-markets-stream-api-openapi.yml
  format: yaml
  label: RivoMarkets Stream API
  slug: rivo-markets-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-stream-api-openapi.yml
- filename: rivo-markets-update-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Update Bot API
  slug: rivo-markets-update-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-update-bot-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RivoMarkets Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/paper-orders
operation_count: 22
overview: 'RivoMarkets exposes 22 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RivoMarkets
provider_slug: rivo-markets
slug: rivo-markets-agentic-access
source_filename: rivo-markets-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rivo-markets-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 17\n    acting: 5\n  by_consequence:\n    read: 17\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/trades\n  method: get\n  operationId: reference_list_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/positions\n  method: get\n  operationId: reference_list_positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/moves\n  method: get\n  operationId: reference_list_moves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/stream\n  method: get\n  operationId: reference_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/markets\n  method: get\n  operationId: reference_list_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/markets/{ref}\n  method: get\n  operationId: reference_get_market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/traders\n  method: get\n  operationId: reference_list_traders\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/traders/{ref}\n  method: get\n  operationId: reference_get_trader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/backtest\n  method: post\n  operationId: reference_backtest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/paper-orders\n  method: post\n  operationId: reference_place_paper_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/paper\n  method: get\n  operationId: reference_get_paper_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bots\n  method: get\n  operationId: reference_list_bots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bots\n  method: post\n  operationId: reference_create_bot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bots/{id}\n  method: get\n  operationId: reference_get_bot\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bots/{id}\n  method: patch\n  operationId: reference_update_bot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bots/{id}\n  method: delete\n  operationId: reference_delete_bot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bots/{id}/audit.csv\n  method: get\n  operationId: reference_download_bot_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /public/agent/biggest_bets_today\n  method: get\n  operationId: biggest_bets_today\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/top_traders\n  method: get\n  operationId: top_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/trader_record\n  method: get\n  operationId: trader_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/game_bets\n  method: get\n  operationId: game_bets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/market_odds\n  method: get\n  operationId:\
  \ market_odds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rivo-markets/agentic-access/rivo-markets-agentic-access.yml
summary_line: 22 operations · 5 acting
tags:
- Prediction Markets
- Trading Terminal
- Copy Trading
- Bots
- Backtesting
- Market Data
---
