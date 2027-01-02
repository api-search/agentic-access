---
acting_count: 0
action_class_counts:
  connected: 23
api_specs:
- filename: pdata-world-compare-api-openapi.yml
  format: yaml
  label: pdata Compare API
  slug: pdata-world-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-compare-api-openapi.yml
- filename: pdata-world-countries-api-openapi.yml
  format: yaml
  label: pdata Countries API
  slug: pdata-world-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-countries-api-openapi.yml
- filename: pdata-world-discovery-api-openapi.yml
  format: yaml
  label: pdata Discovery API
  slug: pdata-world-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-discovery-api-openapi.yml
- filename: pdata-world-events-api-openapi.yml
  format: yaml
  label: pdata Events API
  slug: pdata-world-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-events-api-openapi.yml
- filename: pdata-world-health-api-openapi.yml
  format: yaml
  label: pdata Health API
  slug: pdata-world-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-health-api-openapi.yml
- filename: pdata-world-map-api-openapi.yml
  format: yaml
  label: pdata Map API
  slug: pdata-world-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-map-api-openapi.yml
- filename: pdata-world-markets-api-openapi.yml
  format: yaml
  label: pdata Markets API
  slug: pdata-world-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-markets-api-openapi.yml
- filename: pdata-world-news-api-openapi.yml
  format: yaml
  label: pdata News API
  slug: pdata-world-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-news-api-openapi.yml
- filename: pdata-world-search-api-openapi.yml
  format: yaml
  label: pdata Search API
  slug: pdata-world-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-search-api-openapi.yml
- filename: pdata-world-sitemap-api-openapi.yml
  format: yaml
  label: pdata Sitemap API
  slug: pdata-world-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-sitemap-api-openapi.yml
- filename: pdata-world-summary-api-openapi.yml
  format: yaml
  label: pdata Summary API
  slug: pdata-world-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-summary-api-openapi.yml
- filename: pdata-world-status-api-openapi.yml
  format: yaml
  label: pdata Status API
  slug: pdata-world-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdata-world/openapi/pdata-world-status-api-openapi.yml
consequence_counts:
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: pdata Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'pdata exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: pdata
provider_slug: pdata-world
slug: pdata-world-agentic-access
source_filename: pdata-world-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pdata-world-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/events/in-focus\n  method: get\n  operationId: get_in_focus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{source}/{event_id}\n  method: get\n\
  \  operationId: get_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{source}/{event_id}/brief\n  method: get\n  operationId: get_event_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{source}/{event_id}/history\n  method: get\n  operationId: get_event_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{source}/{event_id}/similar\n  method: get\n  operationId: get_event_similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets\n  method: get\n  operationId: list_markets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/{source}/{market_id}\n  method: get\n  operationId: get_market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/top-movers\n  method: get\n  operationId: top_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/closing-soon\n  method: get\n  operationId: closing_soon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/suggest\n  method: get\n  operationId: search_suggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/v1/summary\n  method: get\n  operationId: get_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/summary/chart\n  method: get\n  operationId: get_summary_chart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: list_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news/movers\n  method: get\n  operationId: list_news_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news/movers/by-category\n  method: get\n  operationId: news_movers_by_category\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/map/heat\n  method: get\n  operationId: map_heat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/map/timeline\n  method: get\n  operationId: map_timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare/pairs\n  method: get\n  operationId: compare_pairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sitemap/events\n  method: get\n  operationId: sitemap_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/sitemap/movers\n  method: get\n  operationId: sitemap_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp-info\n  method: get\n  operationId: mcp_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pdata-world/agentic-access/pdata-world-agentic-access.yml
summary_line: 23 operations
tags:
- Company
- Data
- Prediction-Market
- Finance
- MCP
- Open Data
---
