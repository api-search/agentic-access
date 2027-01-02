---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: metastreams-discovery-api-openapi.yml
  format: yaml
  label: Metastreams Discovery API
  slug: metastreams-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-discovery-api-openapi.yml
- filename: metastreams-ohlcv-api-openapi.yml
  format: yaml
  label: Metastreams Ohlcv API
  slug: metastreams-ohlcv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-ohlcv-api-openapi.yml
- filename: metastreams-prices-api-openapi.yml
  format: yaml
  label: Metastreams Prices API
  slug: metastreams-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-prices-api-openapi.yml
- filename: metastreams-search-api-openapi.yml
  format: yaml
  label: Metastreams Search API
  slug: metastreams-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-search-api-openapi.yml
- filename: metastreams-sessiontokens-api-openapi.yml
  format: yaml
  label: Metastreams Session Tokens API
  slug: metastreams-sessiontokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-sessiontokens-api-openapi.yml
- filename: metastreams-stream-api-openapi.yml
  format: yaml
  label: Metastreams Stream API
  slug: metastreams-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-stream-api-openapi.yml
- filename: metastreams-tokens-api-openapi.yml
  format: yaml
  label: Metastreams Tokens API
  slug: metastreams-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-tokens-api-openapi.yml
- filename: metastreams-trades-api-openapi.yml
  format: yaml
  label: Metastreams Trades API
  slug: metastreams-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trades-api-openapi.yml
- filename: metastreams-trending-api-openapi.yml
  format: yaml
  label: Metastreams Trending API
  slug: metastreams-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trending-api-openapi.yml
- filename: metastreams-wallets-api-openapi.yml
  format: yaml
  label: Metastreams Wallets API
  slug: metastreams-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-wallets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Metastreams Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/trades
operation_count: 14
overview: 'Metastreams exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Metastreams
provider_slug: metastreams
slug: metastreams-agentic-access
source_filename: metastreams-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/metastreams-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 9\n    acting: 5\n  by_consequence:\n    read: 9\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/balances\n  method: get\n  operationId: wallet_balances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discovery\n  method: post\n  operationId: discovery_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/holders\n  method: get\n  operationId: holder_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/native-prices\n  method: get\n  operationId: native_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ohlcv\n  method: get\n  operationId: candle_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolio\n  method: get\n  operationId: wallet_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/positions\n  method:\
  \ get\n  operationId: wallet_positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: asset_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session-tokens\n  method: post\n  operationId: session_token_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stream/connect\n  method: post\n  operationId: stream_connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokens\n  method: get\n  operationId: token_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades\n  method: get\n  operationId: trade_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trades\n  method: post\n  operationId: trade_search\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trending\n  method: post\n  operationId: trending_board\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/metastreams/agentic-access/metastreams-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Company
- Cryptocurrency
- Real-Time Data
- Market Data
---
