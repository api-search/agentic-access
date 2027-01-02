---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: our-world-in-data-charts-api-openapi.yml
  format: yaml
  label: Our World in Data Charts API
  slug: our-world-in-data-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-charts-api-openapi.yml
- filename: our-world-in-data-data-api-openapi.yml
  format: yaml
  label: Our World in Data Data API
  slug: our-world-in-data-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-data-api-openapi.yml
- filename: our-world-in-data-health-api-openapi.yml
  format: yaml
  label: Our World in Data Health API
  slug: our-world-in-data-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-health-api-openapi.yml
- filename: our-world-in-data-images-api-openapi.yml
  format: yaml
  label: Our World in Data Images API
  slug: our-world-in-data-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-images-api-openapi.yml
- filename: our-world-in-data-indicators-api-openapi.yml
  format: yaml
  label: Our World in Data Indicators API
  slug: our-world-in-data-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-indicators-api-openapi.yml
- filename: our-world-in-data-metadata-api-openapi.yml
  format: yaml
  label: Our World in Data Metadata API
  slug: our-world-in-data-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-metadata-api-openapi.yml
- filename: our-world-in-data-search-api-openapi.yml
  format: yaml
  label: Our World in Data Search API
  slug: our-world-in-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-search-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Our World in Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Our World in Data exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Our World in Data
provider_slug: our-world-in-data
slug: our-world-in-data-agentic-access
source_filename: our-world-in-data-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/our-world-in-data-grapher-chart-api-openapi.yml, openapi/our-world-in-data-indicators-semantic-search-api-openapi.yml,\n  openapi/our-world-in-data-site-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /grapher/{slug}\n  method: get\n  operationId: getChartHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.{format}\n  method: get\n  operationId: getChartImage\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.csv\n  method: get\n  operationId: getChartCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.metadata.json\n  method: get\n  operationId: getChartMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.readme.md\n  method: get\n  operationId: getChartReadme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.zip\n  method: get\n  operationId: getChartZip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /grapher/{slug}.config.json\n  method: get\n  operationId: getChartConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.values.json\n  method: get\n  operationId: getChartValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grapher/{slug}.search-result.json\n  method: get\n  operationId: getChartSearchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indicators\n  method: get\n  operationId: search_indicators_semantic_indicators_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/our-world-in-data/agentic-access/our-world-in-data-agentic-access.yml
summary_line: 12 operations
tags:
- Open Data
- Research
- Statistics
- Data Visualization
- Global Development
- Public Health
- Climate
- Non-Profit
---
