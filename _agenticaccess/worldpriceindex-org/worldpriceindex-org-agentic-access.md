---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: worldpriceindex-org-adobe-api-openapi.yml
  format: yaml
  label: World Price Index Adobe API
  slug: worldpriceindex-org-adobe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-adobe-api-openapi.yml
- filename: worldpriceindex-org-apple-products-api-openapi.yml
  format: yaml
  label: World Price Index Apple products API
  slug: worldpriceindex-org-apple-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-apple-products-api-openapi.yml
- filename: worldpriceindex-org-commodities-api-openapi.yml
  format: yaml
  label: World Price Index Commodities API
  slug: worldpriceindex-org-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-commodities-api-openapi.yml
- filename: worldpriceindex-org-commodity-series-api-openapi.yml
  format: yaml
  label: World Price Index Commodity series API
  slug: worldpriceindex-org-commodity-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-commodity-series-api-openapi.yml
- filename: worldpriceindex-org-countries-api-openapi.yml
  format: yaml
  label: World Price Index Countries API
  slug: worldpriceindex-org-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-countries-api-openapi.yml
- filename: worldpriceindex-org-fx-api-openapi.yml
  format: yaml
  label: World Price Index FX API
  slug: worldpriceindex-org-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-fx-api-openapi.yml
- filename: worldpriceindex-org-icloud-api-openapi.yml
  format: yaml
  label: World Price Index I Cloud+ API
  slug: worldpriceindex-org-icloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-icloud-api-openapi.yml
- filename: worldpriceindex-org-indicators-api-openapi.yml
  format: yaml
  label: World Price Index Indicators API
  slug: worldpriceindex-org-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-indicators-api-openapi.yml
- filename: worldpriceindex-org-netflix-api-openapi.yml
  format: yaml
  label: World Price Index Netflix API
  slug: worldpriceindex-org-netflix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-netflix-api-openapi.yml
- filename: worldpriceindex-org-revolut-api-openapi.yml
  format: yaml
  label: World Price Index Revolut API
  slug: worldpriceindex-org-revolut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-revolut-api-openapi.yml
- filename: worldpriceindex-org-series-api-openapi.yml
  format: yaml
  label: World Price Index Series API
  slug: worldpriceindex-org-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-series-api-openapi.yml
- filename: worldpriceindex-org-spotify-api-openapi.yml
  format: yaml
  label: World Price Index Spotify API
  slug: worldpriceindex-org-spotify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldpriceindex-org/openapi/worldpriceindex-org-spotify-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: World Price Index Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'World Price Index exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: World Price Index
provider_slug: worldpriceindex-org
slug: worldpriceindex-org-agentic-access
source_filename: worldpriceindex-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/worldpriceindex-org-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/indicators\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicators/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series/{indicator_slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commodities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commodities/{slug}/series\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commodity-series/{series_slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{code}/snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fx/{base}/{quote}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fx/{base}/{quote}/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apple/products\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apple/products/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apple/products/{slug}/history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/netflix/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/netflix/plans/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spotify/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spotify/plans/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/adobe/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/adobe/plans/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icloud-plus/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/icloud-plus/plans/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/revolut/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/revolut/plans/{slug}/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/worldpriceindex-org/agentic-access/worldpriceindex-org-agentic-access.yml
summary_line: 23 operations
tags:
- Economic Data
- Exchange Rates
- Inflation
- Prices
- Commodities
- Energy
- Interest Rates
- GDP
- Country Data
---
