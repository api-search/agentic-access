---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: dataquant-trade-candles-api-openapi.yml
  format: yaml
  label: DataQuant Candles API
  slug: dataquant-trade-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-candles-api-openapi.yml
- filename: dataquant-trade-instruments-api-openapi.yml
  format: yaml
  label: DataQuant Instruments API
  slug: dataquant-trade-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-instruments-api-openapi.yml
- filename: dataquant-trade-macro-api-openapi.yml
  format: yaml
  label: DataQuant Macro API
  slug: dataquant-trade-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-macro-api-openapi.yml
- filename: dataquant-trade-quota-api-openapi.yml
  format: yaml
  label: DataQuant Quota API
  slug: dataquant-trade-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-quota-api-openapi.yml
- filename: dataquant-trade-screening-api-openapi.yml
  format: yaml
  label: DataQuant Screening API
  slug: dataquant-trade-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-screening-api-openapi.yml
- filename: dataquant-trade-snapshots-api-openapi.yml
  format: yaml
  label: DataQuant Snapshots API
  slug: dataquant-trade-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-snapshots-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DataQuant Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'DataQuant exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DataQuant
provider_slug: dataquant-trade
slug: dataquant-trade-agentic-access
source_filename: dataquant-trade-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/dataquant-trade-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /{market}/symbols\n  method: get\n  operationId: listSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{market}/klines/{symbol}\n  method: get\n  operationId: getCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{market}/klines\n  method: get\n  operationId:\
  \ getCandlesBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{market}/detail/{symbol}\n  method: get\n  operationId: getSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{market}/detail\n  method: get\n  operationId: getSnapshotBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{market}/screen\n  method: get\n  operationId: screenMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro\n  method: get\n  operationId: getMacro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /macro/indicators\n  method: get\n  operationId: listMacroIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro/global\n  method: get\n  operationId: getMacroGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro/global/indicators\n  method: get\n  operationId: listMacroGlobalIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quota\n  method: get\n  operationId: getQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dataquant-trade/agentic-access/dataquant-trade-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Financial Data
- Market Data
- Quantitative Research
---
