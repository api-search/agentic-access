---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: currencycore-currencycore-api-openapi.yml
  format: yaml
  label: CurrencyCore API
  slug: currencycore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-currencycore-api-openapi.yml
- filename: currencycore-ai-api-openapi.yml
  format: yaml
  label: CurrencyCore AI API
  slug: currencycore-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-ai-api-openapi.yml
- filename: currencycore-analytics-api-openapi.yml
  format: yaml
  label: CurrencyCore Analytics API
  slug: currencycore-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-analytics-api-openapi.yml
- filename: currencycore-conversion-api-openapi.yml
  format: yaml
  label: CurrencyCore Conversion API
  slug: currencycore-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-conversion-api-openapi.yml
- filename: currencycore-history-api-openapi.yml
  format: yaml
  label: CurrencyCore History API
  slug: currencycore-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-history-api-openapi.yml
- filename: currencycore-purchasing-power-parity-api-openapi.yml
  format: yaml
  label: CurrencyCore Purchasing power parity API
  slug: currencycore-purchasing-power-parity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-purchasing-power-parity-api-openapi.yml
- filename: currencycore-rates-api-openapi.yml
  format: yaml
  label: CurrencyCore Rates API
  slug: currencycore-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-rates-api-openapi.yml
- filename: currencycore-reference-data-api-openapi.yml
  format: yaml
  label: CurrencyCore Reference data API
  slug: currencycore-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-reference-data-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CurrencyCore Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'CurrencyCore exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CurrencyCore
provider_slug: currencycore
slug: currencycore-agentic-access
source_filename: currencycore-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/currencycore-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /convert\n  method: get\n  operationId: convert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates\n  method: get\n  operationId: rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates/{base}\n  method: get\n  operationId: ratesByBase\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/analysis\n  method: get\n  operationId: historyAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ppp/analysis\n  method: get\n  operationId: pppAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ppp\n  method: get\n  operationId: ppp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volatility\n  method: get\n  operationId: volatility\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /correlation\n  method: get\n  operationId: correlation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drawdown\n  method: get\n  operationId: drawdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safe-haven\n  method: get\n  operationId: safeHaven\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mean-reversion\n  method: get\n  operationId: meanReversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n\
  \  method: get\n  operationId: countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai\n  method: get\n  operationId: ai\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/currencycore/agentic-access/currencycore-agentic-access.yml
summary_line: 15 operations
tags:
- Finance
- Currency
- Exchange
- Analytics
---
