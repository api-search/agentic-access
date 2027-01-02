---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: spytrend-com-ads-api-openapi.yml
  format: yaml
  label: Spytrend Ads API
  slug: spytrend-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-ads-api-openapi.yml
- filename: spytrend-com-entities-api-openapi.yml
  format: yaml
  label: Spytrend Entities API
  slug: spytrend-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-entities-api-openapi.yml
- filename: spytrend-com-trends-api-openapi.yml
  format: yaml
  label: Spytrend Trends API
  slug: spytrend-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-trends-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spytrend Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Spytrend exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spytrend
provider_slug: spytrend-com
slug: spytrend-com-agentic-access
source_filename: spytrend-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/spytrend-com-api-openapi.yml, openapi/spytrend-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/ads\n  method: get\n  operationId: searchAds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/ads/{id}\n  method: get\n  operationId: getAd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - mcp:read\n- path: /api/v1/analytics/trends/{dimension}\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/advertisers/autocomplete\n  method: get\n  operationId: searchAdvertisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/webmasters\n  method: get\n  operationId: searchWebmasters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/webmasters/{id}\n  method: get\n  operationId: getWebmaster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/creo\n  method: get\n  operationId: searchCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/ads\n  method: get\n  operationId: searchAds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/ads/{id}\n  method: get\n  operationId: getAd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/analytics/trends/{dimension}\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - mcp:read\n- path: /api/v1/advertisers/autocomplete\n  method: get\n  operationId: searchAdvertisers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/webmasters\n  method: get\n  operationId: searchWebmasters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/webmasters/{id}\n  method: get\n  operationId: getWebmaster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp:read\n- path: /api/v1/creo\n  method: get\n  operationId: searchCreatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n \
  \   scope:\n    - mcp:read\n"
source_yaml_url: https://artifacts.apis.io/spytrend-com/agentic-access/spytrend-com-agentic-access.yml
summary_line: 14 operations
tags:
- Ad research
- Media Buying
- Ad Spy
- Content AI
- Influencer Data
- E-commerce Intelligence
- Search arbitrage
- Startup Intelligence
---
