---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: kalshispy-com-live-api-key-api-openapi.yml
  format: yaml
  label: KalshiSpy Live (API key) API
  slug: kalshispy-com-live-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshispy-com/openapi/kalshispy-com-live-api-key-api-openapi.yml
- filename: kalshispy-com-market-search-key-optional-api-openapi.yml
  format: yaml
  label: KalshiSpy Market search (key optional) API
  slug: kalshispy-com-market-search-key-optional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshispy-com/openapi/kalshispy-com-market-search-key-optional-api-openapi.yml
- filename: kalshispy-com-public-api-openapi.yml
  format: yaml
  label: KalshiSpy Public API
  slug: kalshispy-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshispy-com/openapi/kalshispy-com-public-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KalshiSpy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'KalshiSpy exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KalshiSpy
provider_slug: kalshispy-com
slug: kalshispy-com-agentic-access
source_filename: kalshispy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kalshispy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/public/markets/search\n  method: get\n  operationId: searchMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/settled-wins\n  method: get\n  operationId: searchSettledWins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/settled-wins/{ticker}\n\
  \  method: get\n  operationId: getSettledWin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/live\n  method: get\n  operationId: getLiveMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/live/{ticker}\n  method: get\n  operationId: getLiveMarket\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/hot\n  method: get\n  operationId: getHotMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whales\n  method: get\n  operationId: getWhales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kalshispy-com/agentic-access/kalshispy-com-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Analytics
- Finance
- Prediction-Market
- Artificial Intelligence
---
