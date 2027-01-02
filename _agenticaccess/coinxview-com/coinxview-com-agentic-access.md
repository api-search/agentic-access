---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: coinxview-com-candles-api-openapi.yml
  format: yaml
  label: CoinXview Candles API
  slug: coinxview-com-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinxview-com/openapi/coinxview-com-candles-api-openapi.yml
- filename: coinxview-com-coins-api-openapi.yml
  format: yaml
  label: CoinXview Coins API
  slug: coinxview-com-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinxview-com/openapi/coinxview-com-coins-api-openapi.yml
- filename: coinxview-com-market-api-openapi.yml
  format: yaml
  label: CoinXview Market API
  slug: coinxview-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinxview-com/openapi/coinxview-com-market-api-openapi.yml
- filename: coinxview-com-risk-api-openapi.yml
  format: yaml
  label: CoinXview Risk API
  slug: coinxview-com-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinxview-com/openapi/coinxview-com-risk-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CoinXview Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'CoinXview exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoinXview
provider_slug: coinxview-com
slug: coinxview-com-agentic-access
source_filename: coinxview-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/coinxview-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /coins\n  method: get\n  operationId: listCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins/{symbol}\n  method: get\n  operationId: getCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk/{symbol}\n  method: get\n  operationId: getRisk\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /global\n  method: get\n  operationId: getGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fear-greed\n  method: get\n  operationId: getFearGreed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ohlc/{symbol}\n  method: get\n  operationId: getOhlc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coinxview-com/agentic-access/coinxview-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Cryptocurrency
- Market Data
- Free
---
