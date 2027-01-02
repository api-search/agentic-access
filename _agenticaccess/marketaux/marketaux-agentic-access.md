---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: marketaux-entities-api-openapi.yml
  format: yaml
  label: MarketAux Entities API
  slug: marketaux-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-entities-api-openapi.yml
- filename: marketaux-news-api-openapi.yml
  format: yaml
  label: MarketAux News API
  slug: marketaux-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-news-api-openapi.yml
- filename: marketaux-sources-api-openapi.yml
  format: yaml
  label: MarketAux Sources API
  slug: marketaux-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-sources-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MarketAux Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MarketAux exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MarketAux
provider_slug: marketaux
slug: marketaux-agentic-access
source_filename: marketaux-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/marketaux-entities-api-openapi.yml, openapi/marketaux-news-api-openapi.yml,\n  openapi/marketaux-sources-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/entity/stats/intraday\n  method: get\n  operationId: getEntityStatsIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/stats/aggregation\n  method: get\n  operationId: getEntityStatsAggregation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/trending/aggregation\n  method: get\n  operationId: getTrendingEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/search\n  method: get\n  operationId: searchEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/type/list\n  method: get\n  operationId: listEntityTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entity/industry/list\n  method: get\n  operationId: listEntityIndustries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/all\n\
  \  method: get\n  operationId: getAllNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/similar/{uuid}\n  method: get\n  operationId: getSimilarNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/uuid/{uuid}\n  method: get\n  operationId: getNewsByUuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/sources\n  method: get\n  operationId: getNewsSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marketaux/agentic-access/marketaux-agentic-access.yml
summary_line: 10 operations
tags:
- News
- Financial News
- Stock Market
- Sentiment Analysis
- Market Data
- Entity Recognition
- Public APIs
---
