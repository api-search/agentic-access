---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: worldbank-classifications-api-openapi.yml
  format: yaml
  label: World Bank Classifications API
  slug: worldbank-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-classifications-api-openapi.yml
- filename: worldbank-countries-api-openapi.yml
  format: yaml
  label: World Bank Countries API
  slug: worldbank-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-countries-api-openapi.yml
- filename: worldbank-indicators-api-openapi.yml
  format: yaml
  label: World Bank Indicators API
  slug: worldbank-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-indicators-api-openapi.yml
- filename: worldbank-regions-api-openapi.yml
  format: yaml
  label: World Bank Regions API
  slug: worldbank-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-regions-api-openapi.yml
- filename: worldbank-sources-api-openapi.yml
  format: yaml
  label: World Bank Sources API
  slug: worldbank-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-sources-api-openapi.yml
- filename: worldbank-topics-api-openapi.yml
  format: yaml
  label: World Bank Topics API
  slug: worldbank-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-topics-api-openapi.yml
- filename: worldbank-data-api-openapi.yml
  format: yaml
  label: World Bank Data API
  slug: worldbank-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-data-api-openapi.yml
- filename: worldbank-metadata-api-openapi.yml
  format: yaml
  label: World Bank Metadata API
  slug: worldbank-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-metadata-api-openapi.yml
- filename: worldbank-other-api-openapi.yml
  format: yaml
  label: World Bank Other API
  slug: worldbank-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-other-api-openapi.yml
- filename: worldbank-search-api-openapi.yml
  format: yaml
  label: World Bank Search API
  slug: worldbank-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldbank/openapi/worldbank-search-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: World Bank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'World Bank exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: World Bank
provider_slug: worldbank
slug: worldbank-agentic-access
source_filename: worldbank-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/worldbank-indicators-api.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /country\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/{country_code}\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/all/indicator/{indicator_id}\n  method: get\n\
  \  operationId: getIndicatorAllCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country/{country_code}/indicator/{indicator_id}\n  method: get\n  operationId: getIndicatorByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indicator\n  method: get\n  operationId: listIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indicator/{indicator_id}\n  method: get\n  operationId: getIndicator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /region\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incomelevel\n  method: get\n  operationId: listIncomeLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lendingtype\n  method: get\n  operationId: listLendingTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /source\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topic\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topic/{topic_id}/indicator\n  method: get\n  operationId: listIndicatorsByTopic\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/worldbank/agentic-access/worldbank-agentic-access.yml
summary_line: 12 operations
tags:
- Development Data
- Global Economics
- GDP
- Poverty
- Health Metrics
- Education
- Climate
- Finance
- World Bank
- Open Data
- Country Data
- Indicators
- Government Data
---
