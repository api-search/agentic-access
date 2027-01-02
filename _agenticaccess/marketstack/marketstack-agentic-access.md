---
acting_count: 0
action_class_counts:
  connected: 45
api_specs:
- filename: marketstack-bonds-api-openapi.yml
  format: yaml
  label: Marketstack Bonds API
  slug: marketstack-bonds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-bonds-api-openapi.yml
- filename: marketstack-commodities-api-openapi.yml
  format: yaml
  label: Marketstack Commodities API
  slug: marketstack-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-commodities-api-openapi.yml
- filename: marketstack-company-ratings-api-openapi.yml
  format: yaml
  label: Marketstack Company Ratings API
  slug: marketstack-company-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-company-ratings-api-openapi.yml
- filename: marketstack-currencies-api-openapi.yml
  format: yaml
  label: Marketstack Currencies API
  slug: marketstack-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-currencies-api-openapi.yml
- filename: marketstack-dividends-api-openapi.yml
  format: yaml
  label: Marketstack Dividends API
  slug: marketstack-dividends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-dividends-api-openapi.yml
- filename: marketstack-edgar-api-openapi.yml
  format: yaml
  label: Marketstack EDGAR API
  slug: marketstack-edgar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-edgar-api-openapi.yml
- filename: marketstack-end-of-day-api-openapi.yml
  format: yaml
  label: Marketstack End Of Day API
  slug: marketstack-end-of-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-end-of-day-api-openapi.yml
- filename: marketstack-exchanges-api-openapi.yml
  format: yaml
  label: Marketstack Exchanges API
  slug: marketstack-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-exchanges-api-openapi.yml
- filename: marketstack-indexes-api-openapi.yml
  format: yaml
  label: Marketstack Indexes API
  slug: marketstack-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-indexes-api-openapi.yml
- filename: marketstack-intraday-api-openapi.yml
  format: yaml
  label: Marketstack Intraday API
  slug: marketstack-intraday-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-intraday-api-openapi.yml
- filename: marketstack-splits-api-openapi.yml
  format: yaml
  label: Marketstack Splits API
  slug: marketstack-splits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-splits-api-openapi.yml
- filename: marketstack-stock-prices-api-openapi.yml
  format: yaml
  label: Marketstack Stock Prices API
  slug: marketstack-stock-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-stock-prices-api-openapi.yml
- filename: marketstack-tickers-api-openapi.yml
  format: yaml
  label: Marketstack Tickers API
  slug: marketstack-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-tickers-api-openapi.yml
- filename: marketstack-timezones-api-openapi.yml
  format: yaml
  label: Marketstack Timezones API
  slug: marketstack-timezones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-timezones-api-openapi.yml
- filename: marketstack-etfs-api-openapi.yml
  format: yaml
  label: Marketstack ET Fs API
  slug: marketstack-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketstack/openapi/marketstack-etfs-api-openapi.yml
consequence_counts:
  read: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Marketstack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Marketstack exposes 45 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Marketstack
provider_slug: marketstack
slug: marketstack-agentic-access
source_filename: marketstack-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/marketstack-bonds-api-openapi.yml, openapi/marketstack-commodities-api-openapi.yml,\n  openapi/marketstack-company-ratings-api-openapi.yml, openapi/marketstack-currencies-api-openapi.yml,\n  openapi/marketstack-dividends-api-openapi.yml, openapi/marketstack-edgar-api-openapi.yml,\n  openapi/marketstack-end-of-day-api-openapi.yml, openapi/marketstack-etfs-api-openapi.yml,\n  openapi/marketstack-exchanges-api-openapi.yml, openapi/marketstack-indexes-api-openapi.yml,\n  openapi/marketstack-intraday-api-openapi.yml, openapi/marketstack-splits-api-openapi.yml,\n  openapi/marketstack-stock-prices-api-openapi.yml, openapi/marketstack-tickers-api-openapi.yml,\n  openapi/marketstack-timezones-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment.\
  \ See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 45\n  by_consequence:\n    read: 45\n  human_in_the_loop_required: 0\noperations:\n- path: /bondlist\n  method: get\n  operationId: getBondlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bond\n  method: get\n  operationId: getBond\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commodities\n  method: get\n  operationId: getCommodities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commoditieshistory\n  method: get\n  operationId: getCommoditieshistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /companyratings\n  method: get\n  operationId: getCompanyratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dividends\n  method: get\n  operationId: getDividends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cik_code\n  method: get\n  operationId: getCikCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company_name\n  method: get\n  operationId: getCompanyName\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /submissions\n  method: get\n  operationId: getSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company_facts\n  method: get\n  operationId: getCompanyFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /concept/accounts_payable\n  method: get\n  operationId: getConceptAccountsPayable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames/accounts_payable/{unit}\n  method: get\n  operationId: getFramesAccountsPayableByUnit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /eod\n  method: get\n  operationId: getEod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eod/latest\n  method: get\n  operationId: getEodLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eod/{date}\n  method: get\n  operationId: getEodByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /etflist\n  method: get\n  operationId: getEtflist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /etfholdings\n  method: get\n  operationId: getEtfholdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges\n  method: get\n  operationId: getExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}\n  method: get\n  operationId: getExchangesByMic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/tickers\n  method: get\n  operationId: getExchangesByMicTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/eod\n  method: get\n  operationId: getExchangesByMicEod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/eod/latest\n  method: get\n \
  \ operationId: getExchangesByMicEodLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/eod/{date}\n  method: get\n  operationId: getExchangesByMicEodByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/intraday\n  method: get\n  operationId: getExchangesByMicIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/intraday/latest\n  method: get\n  operationId: getExchangesByMicIntradayLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{mic}/intraday/{date}\n  method: get\n  operationId: getExchangesByMicIntradayByDate\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexlist\n  method: get\n  operationId: getIndexlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexinfo\n  method: get\n  operationId: getIndexinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intraday\n  method: get\n  operationId: getIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intraday/latest\n  method: get\n  operationId: getIntradayLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /intraday/{date}\n  method: get\n  operationId: getIntradayByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /splits\n  method: get\n  operationId: getSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stockprice\n  method: get\n  operationId: getStockprice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}\n  method: get\n  operationId: getTickersBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/eod\n  method: get\n  operationId: getTickersBySymbolEod\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/splits\n  method: get\n  operationId: getTickersBySymbolSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/dividends\n  method: get\n  operationId: getTickersBySymbolDividends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/intraday\n  method: get\n  operationId: getTickersBySymbolIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/eod/{date}\n  method: get\n  operationId: getTickersBySymbolEodByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/eod/latest\n  method: get\n  operationId: getTickersBySymbolEodLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}/intraday/latest\n  method: get\n  operationId: getTickersBySymbolIntradayLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickerslist\n  method: get\n  operationId: getTickerslist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickerinfo\n  method: get\n  operationId: getTickerinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /timezones\n  method: get\n  operationId:\
  \ getTimezones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marketstack/agentic-access/marketstack-agentic-access.yml
summary_line: 45 operations
tags:
- Finance
- Stock Market
- Market Data
- End of Day
- Intraday Data
- Commodities
- Bonds
- ETFs
- SEC EDGAR
- Dividends
---
