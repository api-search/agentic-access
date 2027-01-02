---
acting_count: 0
action_class_counts:
  connected: 28
api_specs:
- filename: rapidtradeview-trade-earnings-api-openapi.yml
  format: yaml
  label: RapidTradeView Earnings API
  slug: rapidtradeview-trade-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidtradeview-trade/openapi/rapidtradeview-trade-earnings-api-openapi.yml
- filename: rapidtradeview-trade-picks-api-openapi.yml
  format: yaml
  label: RapidTradeView Picks API
  slug: rapidtradeview-trade-picks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidtradeview-trade/openapi/rapidtradeview-trade-picks-api-openapi.yml
- filename: rapidtradeview-trade-search-api-openapi.yml
  format: yaml
  label: RapidTradeView Search API
  slug: rapidtradeview-trade-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidtradeview-trade/openapi/rapidtradeview-trade-search-api-openapi.yml
- filename: rapidtradeview-trade-smart-money-api-openapi.yml
  format: yaml
  label: RapidTradeView Smart Money API
  slug: rapidtradeview-trade-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidtradeview-trade/openapi/rapidtradeview-trade-smart-money-api-openapi.yml
- filename: rapidtradeview-trade-ticker-api-openapi.yml
  format: yaml
  label: RapidTradeView Ticker API
  slug: rapidtradeview-trade-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rapidtradeview-trade/openapi/rapidtradeview-trade-ticker-api-openapi.yml
consequence_counts:
  read: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RapidTradeView Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'RapidTradeView exposes 28 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RapidTradeView
provider_slug: rapidtradeview-trade
slug: rapidtradeview-trade-agentic-access
source_filename: rapidtradeview-trade-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/rapidtradeview-trade-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 28\n  by_consequence:\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/{ticker}\n  method: get\n  operationId: getPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/{ticker}\n  method: get\n  operationId: getStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /technical/{ticker}\n  method: get\n  operationId: getTechnical\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verdict/{ticker}\n  method: get\n  operationId: getVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consensus/{ticker}\n  method: get\n  operationId: getConsensus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news-sentiment/{ticker}\n  method: get\n  operationId: getNewsSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /social/{ticker}\n  method: get\n  operationId: getSocial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/{ticker}\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ohlcv/{ticker}\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshot/{ticker}\n  method: get\n  operationId: getSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snapshot/{ticker}/closes\n  method: get\n  operationId: getStoredCloses\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notable/{ticker}\n  method: get\n  operationId: getSmartMoneyForTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notable/congress\n  method: get\n  operationId: getCongressTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notable/feed\n  method: get\n  operationId: getSmartMoneyFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notable/figures/{slug}\n  method: get\n  operationId: getFigure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notable/evidence\n\
  \  method: get\n  operationId: getSignalEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eps/{ticker}\n  method: get\n  operationId: getEps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{ticker}\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings\n  method: get\n  operationId: getEarningsCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings/reports\n  method: get\n  operationId: listEarningsReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings/reports/latest\n  method: get\n  operationId: getLatestEarningsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings/reports/{id}\n  method: get\n  operationId: getEarningsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips/daily\n  method: get\n  operationId: getDailyPicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips/daily/{trade_date}\n  method: get\n  operationId: getDailyPicksForDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips/archive-dates\n  method: get\n\
  \  operationId: getArchiveDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips/scoreboard\n  method: get\n  operationId: getScoreboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tips/history/{ticker}\n  method: get\n  operationId: getPickHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rapidtradeview-trade/agentic-access/rapidtradeview-trade-agentic-access.yml
summary_line: 28 operations
tags:
- Finance
- Stock Market
- Insider Trading
- Data Analytics
- Education
---
