---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
  format: yaml
  label: SearchData API Bluesky Public XRPC API
  slug: searchdataapi-com-bluesky-public-xrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-bluesky-public-xrpc-api-openapi.yml
- filename: searchdataapi-com-duckduckgo-direct-api-openapi.yml
  format: yaml
  label: SearchData API DuckDuckGo Direct API
  slug: searchdataapi-com-duckduckgo-direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-duckduckgo-direct-api-openapi.yml
- filename: searchdataapi-com-google-trends-api-openapi.yml
  format: yaml
  label: SearchData API Google Trends API
  slug: searchdataapi-com-google-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-google-trends-api-openapi.yml
- filename: searchdataapi-com-real-time-news-wire-api-openapi.yml
  format: yaml
  label: SearchData API Real-Time News Wire API
  slug: searchdataapi-com-real-time-news-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-real-time-news-wire-api-openapi.yml
- filename: searchdataapi-com-search-trends-velocity-api-openapi.yml
  format: yaml
  label: SearchData API Search Trends & Velocity API
  slug: searchdataapi-com-search-trends-velocity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-search-trends-velocity-api-openapi.yml
- filename: searchdataapi-com-typeahead-autocomplete-api-openapi.yml
  format: yaml
  label: SearchData API Typeahead Autocomplete API
  slug: searchdataapi-com-typeahead-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-typeahead-autocomplete-api-openapi.yml
- filename: searchdataapi-com-web-search-serp-api-openapi.yml
  format: yaml
  label: SearchData API Web Search & SERP API
  slug: searchdataapi-com-web-search-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchdataapi-com/openapi/searchdataapi-com-web-search-serp-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SearchData API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'SearchData API exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SearchData API
provider_slug: searchdataapi-com
slug: searchdataapi-com-agentic-access
source_filename: searchdataapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/searchdataapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ai-overview\n  method: get\n  operationId: v1_ai_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shopping\n  method: get\n  operationId: v1_shopping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: v1_search\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/realtime\n  method: get\n  operationId: v1_trends_realtime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/interest\n  method: get\n  operationId: v1_trends_interest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/geo\n  method: get\n  operationId: v1_trends_geo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/related\n  method: get\n  operationId: v1_trends_related\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/news/search\n  method: get\n  operationId: v1_news_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/top\n  method: get\n  operationId: v1_news_top\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/autocomplete\n  method: get\n  operationId: v1_autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/duckduckgo/instant-answer\n  method: get\n  operationId: duckduckgoInstantAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/duckduckgo/suggestions\n  method: get\n  operationId: duckduckgoSuggestions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/duckduckgo/news\n  method: get\n  operationId: duckduckgoNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bluesky/trending\n  method: get\n  operationId: blueskyTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bluesky/hashtag\n  method: get\n  operationId: blueskyHashtag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bluesky/feed\n  method: get\n  operationId: blueskyFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/searchdataapi-com/agentic-access/searchdataapi-com-agentic-access.yml
summary_line: 16 operations
tags:
- Search
- SERP
- Google Trends
- News
- Autocomplete
- MCP
- AI Agents
- RAG
- SEO
- x402
---
