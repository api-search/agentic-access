---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 17
api_specs:
- filename: traderspy-app-ai-signals-api-openapi.yml
  format: yaml
  label: TraderSpy AI signals API
  slug: traderspy-app-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-ai-signals-api-openapi.yml
- filename: traderspy-app-analysis-api-openapi.yml
  format: yaml
  label: TraderSpy Analysis API
  slug: traderspy-app-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-analysis-api-openapi.yml
- filename: traderspy-app-market-data-api-openapi.yml
  format: yaml
  label: TraderSpy Market data API
  slug: traderspy-app-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-market-data-api-openapi.yml
- filename: traderspy-app-smart-money-api-openapi.yml
  format: yaml
  label: TraderSpy Smart money API
  slug: traderspy-app-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-smart-money-api-openapi.yml
- filename: traderspy-app-your-strategies-api-openapi.yml
  format: yaml
  label: TraderSpy Your strategies API
  slug: traderspy-app-your-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traderspy-app/openapi/traderspy-app-your-strategies-api-openapi.yml
consequence_counts:
  read: 17
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TraderSpy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'TraderSpy exposes 19 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TraderSpy
provider_slug: traderspy-app
slug: traderspy-app-agentic-access
source_filename: traderspy-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/traderspy-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 17\n    acting: 2\n  by_consequence:\n    read: 17\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/signals\n  method: get\n  operationId: signalsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/stats\n  method: get\n  operationId: signalsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/{id}\n  method: get\n\
  \  operationId: signalsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/traders\n  method: get\n  operationId: tradersList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/traders/elite\n  method: get\n  operationId: tradersElite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/traders/{source}/{traderId}\n  method: get\n  operationId: tradersGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/traders/{source}/{traderId}/history\n  method: get\n  operationId: tradersHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/positions\n  method: get\n  operationId: positionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/stats\n  method: get\n  operationId: smartMoneyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money/exchanges\n  method: get\n  operationId: smartMoneyExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/prices\n  method: get\n  operationId: marketPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/market/candles\n  method: get\n  operationId: marketCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/symbols\n  method: get\n  operationId: marketSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/derivatives\n  method: get\n  operationId: marketDerivatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/technicals\n  method: get\n  operationId: technicalsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screener\n  method: post\n  operationId: screenerRun\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/backtest\n  method: post\n  operationId: backtestRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/strategies\n  method: get\n  operationId: strategiesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/strategies/alerts\n  method: get\n  operationId: strategiesAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n"
source_yaml_url: https://artifacts.apis.io/traderspy-app/agentic-access/traderspy-app-agentic-access.yml
summary_line: 19 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Analytics
- Market Data
---
