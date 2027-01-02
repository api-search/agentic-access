---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: stockmarketscan-com-health-api-openapi.yml
  format: yaml
  label: StockMarketScan Health API
  slug: stockmarketscan-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-health-api-openapi.yml
- filename: stockmarketscan-com-market-breadth-api-openapi.yml
  format: yaml
  label: StockMarketScan Market Breadth API
  slug: stockmarketscan-com-market-breadth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-market-breadth-api-openapi.yml
- filename: stockmarketscan-com-options-flow-api-openapi.yml
  format: yaml
  label: StockMarketScan Options Flow API
  slug: stockmarketscan-com-options-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-options-flow-api-openapi.yml
- filename: stockmarketscan-com-patterns-api-openapi.yml
  format: yaml
  label: StockMarketScan Patterns API
  slug: stockmarketscan-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-patterns-api-openapi.yml
- filename: stockmarketscan-com-screeners-api-openapi.yml
  format: yaml
  label: StockMarketScan Screeners API
  slug: stockmarketscan-com-screeners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-screeners-api-openapi.yml
- filename: stockmarketscan-com-search-api-openapi.yml
  format: yaml
  label: StockMarketScan Search API
  slug: stockmarketscan-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-search-api-openapi.yml
- filename: stockmarketscan-com-stock-data-api-openapi.yml
  format: yaml
  label: StockMarketScan Stock Data API
  slug: stockmarketscan-com-stock-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-stock-data-api-openapi.yml
- filename: stockmarketscan-com-trends-api-openapi.yml
  format: yaml
  label: StockMarketScan Trends API
  slug: stockmarketscan-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockmarketscan-com/openapi/stockmarketscan-com-trends-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StockMarketScan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'StockMarketScan exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StockMarketScan
provider_slug: stockmarketscan-com
slug: stockmarketscan-com-agentic-access
source_filename: stockmarketscan-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stockmarketscan-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screeners\n  method: get\n  operationId: listScreeners\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screeners/{slug}\n  method: get\n  operationId: getScreenerRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patterns/{symbol}\n  method: get\n  operationId: getSymbolPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patterns\n  method: post\n  operationId: searchPatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /options-flow\n  method: get\n  operationId: getOptionsFlowDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /options-flow/{symbol}\n  method: get\n  operationId: getOptionsFlowTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /options-flow/signals\n  method: get\n  operationId: getOptionsFlowRanked\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /options-flow/sentiment\n  method: get\n  operationId: getOptionsFlowSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /options-flow/unusual\n  method: get\n  operationId: getUnusualOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trend-connections\n  method: get\n  operationId: getTrendConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market-momentum\n  method: get\n  operationId: getMarketMomentum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/symbols\n  method: get\n  operationId: searchSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/screeners\n  method: get\n  operationId: searchScreenersBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /stocks/{symbol}\n  method: get\n  operationId: getStock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{symbol}/candles\n  method: get\n  operationId: getCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stockmarketscan-com/agentic-access/stockmarketscan-com-agentic-access.yml
summary_line: 18 operations
tags:
- Finance
- Stock Screening
- Data
- Analytics
- Investment
---
