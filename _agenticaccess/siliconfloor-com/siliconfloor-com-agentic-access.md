---
acting_count: 0
action_class_counts:
  connected: 45
api_specs:
- filename: siliconfloor-com-companies-api-openapi.yml
  format: yaml
  label: Silicon Floor Companies API
  slug: siliconfloor-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-companies-api-openapi.yml
- filename: siliconfloor-com-filings-api-openapi.yml
  format: yaml
  label: Silicon Floor Filings API
  slug: siliconfloor-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-filings-api-openapi.yml
- filename: siliconfloor-com-fundamentals-api-openapi.yml
  format: yaml
  label: Silicon Floor Fundamentals API
  slug: siliconfloor-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-fundamentals-api-openapi.yml
- filename: siliconfloor-com-insiders-api-openapi.yml
  format: yaml
  label: Silicon Floor Insiders API
  slug: siliconfloor-com-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-insiders-api-openapi.yml
- filename: siliconfloor-com-market-api-openapi.yml
  format: yaml
  label: Silicon Floor Market API
  slug: siliconfloor-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-market-api-openapi.yml
- filename: siliconfloor-com-meta-api-openapi.yml
  format: yaml
  label: Silicon Floor Meta API
  slug: siliconfloor-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-meta-api-openapi.yml
- filename: siliconfloor-com-news-api-openapi.yml
  format: yaml
  label: Silicon Floor News API
  slug: siliconfloor-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-news-api-openapi.yml
- filename: siliconfloor-com-ownership-api-openapi.yml
  format: yaml
  label: Silicon Floor Ownership API
  slug: siliconfloor-com-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-ownership-api-openapi.yml
- filename: siliconfloor-com-prices-api-openapi.yml
  format: yaml
  label: Silicon Floor Prices API
  slug: siliconfloor-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-prices-api-openapi.yml
- filename: siliconfloor-com-screens-api-openapi.yml
  format: yaml
  label: Silicon Floor Screens API
  slug: siliconfloor-com-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-screens-api-openapi.yml
- filename: siliconfloor-com-signals-api-openapi.yml
  format: yaml
  label: Silicon Floor Signals API
  slug: siliconfloor-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siliconfloor-com/openapi/siliconfloor-com-signals-api-openapi.yml
consequence_counts:
  read: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Silicon Floor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Silicon Floor exposes 45 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Silicon Floor
provider_slug: siliconfloor-com
slug: siliconfloor-com-agentic-access
source_filename: siliconfloor-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/siliconfloor-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 45\n  by_consequence:\n    read: 45\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/desk\n  method: get\n  operationId: getDesk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market\n  method: get\n  operationId: getMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/map\n  method: get\n  operationId: getMarketMap\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/highlights\n  method: get\n  operationId: getHighlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/menu\n  method: get\n  operationId: getMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series/{symbol}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/intraday/{symbol}\n  method: get\n  operationId: getIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/indicators/{symbol}\n  method: get\n  operationId: getIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/signals\n  method: get\n  operationId: getSignalStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/financials/{symbol}\n  method: get\n  operationId: getFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/figures/{symbol}/{metric}\n  method: get\n  operationId: getFigureHistory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dividends\n  method: get\n  operationId: getDividends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/{symbol}\n  method: get\n  operationId: getOwnership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/{symbol}/answer\n  method: get\n  operationId: getOwnershipAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/{symbol}/history\n  method: get\n  operationId: getOwnershipHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ownership/{symbol}/moves\n  method: get\n  operationId: getOwnershipMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/who-owns\n  method: get\n  operationId: getWhoOwns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/holders\n  method: get\n  operationId: getHolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/holders/{key}\n  method: get\n  operationId: getHolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insiders\n  method: get\n  operationId:\
  \ getInsiders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider-trading\n  method: get\n  operationId: getInsiderTrading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider-trading/{quarter}\n  method: get\n  operationId: getInsiderTradingQuarter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/big-money\n  method: get\n  operationId: getFundFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/big-money/{quarter}\n  method: get\n  operationId: getFundFlowsQuarter\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/13f\n  method: get\n  operationId: get13F\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funds/{symbol}\n  method: get\n  operationId: getFunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: getCompanyIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pre-ipo\n  method: get\n  operationId: getPreIpoIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pre-ipo/{key}\n  method: get\n  operationId:\
  \ getPreIpo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/graph\n  method: get\n  operationId: getGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-investors\n  method: get\n  operationId: getAiInvestors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/short-interest\n  method: get\n  operationId: getShortInterest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings\n  method: get\n  operationId: getFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/stats/filings\n  method: get\n  operationId: getFilingStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{symbol}\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{slug}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: listComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare/{slug}\n  method: get\n  operationId: getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sources\n\
  \  method: get\n  operationId: getSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schema\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/siliconfloor-com/agentic-access/siliconfloor-com-agentic-access.yml
summary_line: 45 operations
tags:
- Artificial Intelligence
- Finance
- Stock Data
- Semiconductors
- Data Platform
---
