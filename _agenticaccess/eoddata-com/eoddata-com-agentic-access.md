---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: eoddata-com-openapi.yml
  format: yaml
  label: EODData API
  slug: eoddata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eoddata-com/openapi/eoddata-com-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EODData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'EODData exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EODData
provider_slug: eoddata-com
slug: eoddata-com-agentic-access
source_filename: eoddata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/eoddata-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /ExchangeType/List\n  method: get\n  operationId: ExchangeTypeList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /SymbolType/List\n  method: get\n  operationId: SymbolTypeList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Country/List\n  method: get\n  operationId: CountryList\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Currency/List\n  method: get\n  operationId: CurrencyList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Exchange/List\n  method: get\n  operationId: ExchangeList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Exchange/Get/{exchangeCode}\n  method: get\n  operationId: ExchangeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Symbol/List/{exchangeCode}\n  method: get\n  operationId: SymbolList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /Symbol/Get/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: SymbolGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Symbol/ListBySymbol/{symbolCode}\n  method: get\n  operationId: SymbolListBySymbolCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Symbol/Search/{searchString}\n  method: get\n  operationId: SymbolSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Profile/List/{exchangeCode}\n  method: get\n  operationId: ProfileListByExchangeCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Profile/Get/{exchangeCode}/{symbolCode}\n\
  \  method: get\n  operationId: ProfileGetBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Splits/List/{exchangeCode}\n  method: get\n  operationId: SplitListByExchange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Splits/List/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: SplitListBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Dividends/List/{exchangeCode}\n  method: get\n  operationId: DividendListByExchange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Dividends/List/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: DividendListBySymbol\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Quote/List/{exchangeCode}\n  method: get\n  operationId: QuoteListByExchange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Quote/Get/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: QuoteGetBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Quote/List/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: QuoteListBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Fundamental/List/{exchangeCode}\n  method: get\n  operationId: FundamentalListByExchangeCode\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Fundamental/Get/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: FundamentalGetBySymbolCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Technical/List/{exchangeCode}\n  method: get\n  operationId: TechnicalListByExchangeCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Technical/Get/{exchangeCode}/{symbolCode}\n  method: get\n  operationId: TechnicalGetBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/eoddata-com/agentic-access/eoddata-com-agentic-access.yml
summary_line: 23 operations
tags:
- Stock Data
- Historical Data
- Intraday Data
- Data Feed
- Market Data
- Fundamentals
- Technical Indicators
- SOAP
---
