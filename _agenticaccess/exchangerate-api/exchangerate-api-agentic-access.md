---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: exchangerate-api-enriched-data-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Enriched Data API
  slug: exchangerate-api-enriched-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-enriched-data-api-openapi.yml
- filename: exchangerate-api-historical-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Historical Rates API
  slug: exchangerate-api-historical-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-historical-rates-api-openapi.yml
- filename: exchangerate-api-latest-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Latest Rates API
  slug: exchangerate-api-latest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-latest-rates-api-openapi.yml
- filename: exchangerate-api-open-access-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Open Access API
  slug: exchangerate-api-open-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-open-access-api-openapi.yml
- filename: exchangerate-api-pair-conversion-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Pair Conversion API
  slug: exchangerate-api-pair-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-pair-conversion-api-openapi.yml
- filename: exchangerate-api-quota-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Quota API
  slug: exchangerate-api-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-quota-api-openapi.yml
- filename: exchangerate-api-supported-codes-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Supported Codes API
  slug: exchangerate-api-supported-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-supported-codes-api-openapi.yml
- filename: exchangerate-api-account-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Account API
  slug: exchangerate-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-account-api-openapi.yml
- filename: exchangerate-api-currencies-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Currencies API
  slug: exchangerate-api-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-currencies-api-openapi.yml
- filename: exchangerate-api-latest-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Latest API
  slug: exchangerate-api-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-latest-api-openapi.yml
- filename: exchangerate-api-exchange-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Exchange Rates API
  slug: exchangerate-api-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-exchange-rates-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ExchangeRate-API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'ExchangeRate-API exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ExchangeRate-API
provider_slug: exchangerate-api
slug: exchangerate-api-agentic-access
source_filename: exchangerate-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/exchangerate-api-account-api-openapi.yml, openapi/exchangerate-api-currencies-api-openapi.yml,\n  openapi/exchangerate-api-enriched-data-api-openapi.yml, openapi/exchangerate-api-exchange-rates-api-openapi.yml,\n  openapi/exchangerate-api-historical-rates-api-openapi.yml, openapi/exchangerate-api-latest-api-openapi.yml,\n  openapi/exchangerate-api-latest-rates-api-openapi.yml, openapi/exchangerate-api-open-access-api-openapi.yml,\n  openapi/exchangerate-api-pair-conversion-api-openapi.yml, openapi/exchangerate-api-quota-api-openapi.yml,\n  openapi/exchangerate-api-supported-codes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n\
  \  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /{apiKey}/quota\n  method: get\n  operationId: getQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/codes\n  method: get\n  operationId: getSupportedCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/enriched/{base_code}/{target_code}\n  method: get\n  operationId: getEnrichedPair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/latest/{baseCurrency}\n  method: get\n  operationId: getLatestRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /latest/{baseCurrency}\n  method: get\n  operationId: getLatestRatesBearer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/pair/{baseCurrency}/{targetCurrency}\n  method: get\n  operationId: getPairRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/pair/{baseCurrency}/{targetCurrency}/{amount}\n  method: get\n  operationId: getPairConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/history/{baseCurrency}/{year}/{month}/{day}\n  method: get\n  operationId: getHistoricalRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/history/{base_code}/{year}/{month}/{day}\n\
  \  method: get\n  operationId: getHistoricalRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/history/{base_code}/{year}/{month}/{day}/{amount}\n  method: get\n  operationId: getHistoricalRatesWithAmount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest/{base_currency}\n  method: get\n  operationId: getLatestByBaseCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/latest/{base_code}\n  method: get\n  operationId: getLatestRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest/{base_code}\n  method: get\n  operationId: getOpenAccessLatest\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/pair/{base_code}/{target_code}\n  method: get\n  operationId: getPairConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/pair/{base_code}/{target_code}/{amount}\n  method: get\n  operationId: getPairConversionWithAmount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/quota\n  method: get\n  operationId: getQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{api_key}/codes\n  method: get\n  operationId: getSupportedCodes\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/exchangerate-api/agentic-access/exchangerate-api-agentic-access.yml
summary_line: 17 operations
tags:
- Foreign Exchange
- Financial Data
- Currency Conversion
- Public APIs
- Forex Data
- E-Commerce
- Dashboards
- Spreadsheets
---
