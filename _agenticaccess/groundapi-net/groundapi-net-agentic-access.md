---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: groundapi-net-finance-data-api-openapi.yml
  format: yaml
  label: GroundAPI Finance - Data API
  slug: groundapi-net-finance-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundapi-net/openapi/groundapi-net-finance-data-api-openapi.yml
- filename: groundapi-net-finance-market-api-openapi.yml
  format: yaml
  label: GroundAPI Finance - Market API
  slug: groundapi-net-finance-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundapi-net/openapi/groundapi-net-finance-market-api-openapi.yml
- filename: groundapi-net-finance-search-api-openapi.yml
  format: yaml
  label: GroundAPI Finance - Search API
  slug: groundapi-net-finance-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundapi-net/openapi/groundapi-net-finance-search-api-openapi.yml
- filename: groundapi-net-finance-stock-api-openapi.yml
  format: yaml
  label: GroundAPI Finance - Stock API
  slug: groundapi-net-finance-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundapi-net/openapi/groundapi-net-finance-stock-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GroundAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'GroundAPI exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GroundAPI
provider_slug: groundapi-net
slug: groundapi-net-agentic-access
source_filename: groundapi-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/groundapi-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/finance/stock\n  method: get\n  operationId: stock_v1_finance_stock_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finance/stock/screen\n  method: get\n  operationId: screen_stocks_v1_finance_stock_screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finance/market\n\
  \  method: get\n  operationId: market_v1_finance_market_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finance/search\n  method: get\n  operationId: search_v1_finance_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finance/gold-price\n  method: get\n  operationId: gold_price_v1_finance_gold_price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/groundapi-net/agentic-access/groundapi-net-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Finance
- Artificial Intelligence
- Data
- Market Data
- China
---
