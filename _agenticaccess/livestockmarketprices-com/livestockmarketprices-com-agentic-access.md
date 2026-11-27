---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: livestockmarketprices-com-benchmarks-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Benchmarks API
  slug: livestockmarketprices-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-benchmarks-api-openapi.yml
- filename: livestockmarketprices-com-coverage-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Coverage API
  slug: livestockmarketprices-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-coverage-api-openapi.yml
- filename: livestockmarketprices-com-data-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Data API
  slug: livestockmarketprices-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-data-api-openapi.yml
- filename: livestockmarketprices-com-healthz-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Healthz API
  slug: livestockmarketprices-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-healthz-api-openapi.yml
- filename: livestockmarketprices-com-methodologies-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Methodologies API
  slug: livestockmarketprices-com-methodologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-methodologies-api-openapi.yml
- filename: livestockmarketprices-com-openapi-json-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Openapi.json API
  slug: livestockmarketprices-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-openapi-json-api-openapi.yml
- filename: livestockmarketprices-com-prices-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Prices API
  slug: livestockmarketprices-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-prices-api-openapi.yml
- filename: livestockmarketprices-com-reports-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Reports API
  slug: livestockmarketprices-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-reports-api-openapi.yml
- filename: livestockmarketprices-com-valuations-api-openapi.yml
  format: yaml
  label: Livestock Market Prices Valuations API
  slug: livestockmarketprices-com-valuations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livestockmarketprices-com/openapi/livestockmarketprices-com-valuations-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Livestock Market Prices Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Livestock Market Prices exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Livestock Market Prices
provider_slug: livestockmarketprices-com
slug: livestockmarketprices-com-agentic-access
source_filename: livestockmarketprices-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/livestockmarketprices-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/benchmarks/usda-cattle\n  method: get\n  operationId: getUsdaCattleBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices\n  method: get\n\
  \  operationId: listPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{report_id}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/methodologies\n  method: get\n  operationId: listMethodologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/methodologies/{version}\n  method: get\n  operationId: getMethodology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/valuations\n  method: post\n  operationId: estimateValuation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/prices.csv\n  method: get\n  operationId: downloadPricesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/livestockmarketprices-com/agentic-access/livestockmarketprices-com-agentic-access.yml
summary_line: 10 operations
tags:
- Livestock
- Agriculture
- Market Data
- Prices
---
