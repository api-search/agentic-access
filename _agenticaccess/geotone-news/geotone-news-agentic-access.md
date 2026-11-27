---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: geotone-news-briefings-api-openapi.yml
  format: yaml
  label: Geotone Briefings API
  slug: geotone-news-briefings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-briefings-api-openapi.yml
- filename: geotone-news-countries-api-openapi.yml
  format: yaml
  label: Geotone Countries API
  slug: geotone-news-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-countries-api-openapi.yml
- filename: geotone-news-outbreaks-api-openapi.yml
  format: yaml
  label: Geotone Outbreaks API
  slug: geotone-news-outbreaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-outbreaks-api-openapi.yml
- filename: geotone-news-relations-api-openapi.yml
  format: yaml
  label: Geotone Relations API
  slug: geotone-news-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-relations-api-openapi.yml
- filename: geotone-news-topics-api-openapi.yml
  format: yaml
  label: Geotone Topics API
  slug: geotone-news-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-topics-api-openapi.yml
- filename: geotone-news-trending-api-openapi.yml
  format: yaml
  label: Geotone Trending API
  slug: geotone-news-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geotone-news/openapi/geotone-news-trending-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Geotone Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Geotone exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Geotone
provider_slug: geotone-news
slug: geotone-news-agentic-access
source_filename: geotone-news-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/geotone-news-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/topics\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics/{slug}\n  method: get\n  operationId: getTopic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: listCountries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/{iso2}\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/outbreaks\n  method: get\n  operationId: getOutbreaks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/relations/{pair}\n  method: get\n  operationId: getRelation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/briefings/{date}\n  method: get\n  operationId: getBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geotone-news/agentic-access/geotone-news-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- News
- Media Analytics
- Geopolitics
- Data
---
