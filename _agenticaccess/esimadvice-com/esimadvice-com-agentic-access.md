---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: esimadvice-com-countries-api-openapi.yml
  format: yaml
  label: eSIMAdvice Countries API
  slug: esimadvice-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-countries-api-openapi.yml
- filename: esimadvice-com-freshness-json-api-openapi.yml
  format: yaml
  label: eSIMAdvice Freshness.json API
  slug: esimadvice-com-freshness-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-freshness-json-api-openapi.yml
- filename: esimadvice-com-mcp-api-openapi.yml
  format: yaml
  label: eSIMAdvice MCP API
  slug: esimadvice-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-mcp-api-openapi.yml
- filename: esimadvice-com-price-index-csv-api-openapi.yml
  format: yaml
  label: eSIMAdvice Price Index.csv API
  slug: esimadvice-com-price-index-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-price-index-csv-api-openapi.yml
- filename: esimadvice-com-price-index-json-api-openapi.yml
  format: yaml
  label: eSIMAdvice Price Index.json API
  slug: esimadvice-com-price-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-price-index-json-api-openapi.yml
- filename: esimadvice-com-providers-api-openapi.yml
  format: yaml
  label: eSIMAdvice Providers API
  slug: esimadvice-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimadvice-com/openapi/esimadvice-com-providers-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: eSIMAdvice Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'eSIMAdvice exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: eSIMAdvice
provider_slug: esimadvice-com
slug: esimadvice-com-agentic-access
source_filename: esimadvice-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/esimadvice-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 1\n    connected: 7\n  by_consequence:\n    write: 1\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/countries/{slug}/plans\n  method: get\n  operationId: listCountryPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}/plans\n  method: get\n  operationId: listProviderPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-index.csv\n  method: get\n  operationId: downloadPriceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-index.json\n  method: get\n  operationId:\
  \ getPriceIndexJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /freshness.json\n  method: get\n  operationId: getFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/esimadvice-com/agentic-access/esimadvice-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Travel
- eSIM
- Data
- Free
---
