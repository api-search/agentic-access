---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: streamrank-io-catalog-api-openapi.yml
  format: yaml
  label: StreamRank Catalog API
  slug: streamrank-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-catalog-api-openapi.yml
- filename: streamrank-io-channel-charts-api-openapi.yml
  format: yaml
  label: StreamRank Channel Charts API
  slug: streamrank-io-channel-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-channel-charts-api-openapi.yml
- filename: streamrank-io-channels-api-openapi.yml
  format: yaml
  label: StreamRank Channels API
  slug: streamrank-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-channels-api-openapi.yml
- filename: streamrank-io-charts-api-openapi.yml
  format: yaml
  label: StreamRank Charts API
  slug: streamrank-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-charts-api-openapi.yml
- filename: streamrank-io-titles-api-openapi.yml
  format: yaml
  label: StreamRank Titles API
  slug: streamrank-io-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-titles-api-openapi.yml
- filename: streamrank-io-trending-api-openapi.yml
  format: yaml
  label: StreamRank Trending API
  slug: streamrank-io-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamrank-io/openapi/streamrank-io-trending-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StreamRank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'StreamRank exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StreamRank
provider_slug: streamrank-io
slug: streamrank-io-agentic-access
source_filename: streamrank-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/streamrank-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/charts\n  method: get\n  operationId: getCharts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channel-charts\n  method: get\n  operationId: getChannelChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/titles\n  method: get\n  operationId: searchTitles\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/titles/{id}\n  method: get\n  operationId: getTitle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/titles/{id}/rankings\n  method: get\n  operationId: getTitleRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trending/titles\n  method: get\n  operationId: getTrendingTitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/titles/{id}/trend\n  method: get\n  operationId: getTitleTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/titles/{id}/signals\n  method: get\n  operationId: getTitleSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trending/breakouts\n  method: get\n  operationId: getBreakouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trending/breakouts/history\n  method: get\n  operationId: getBreakoutHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/streamrank-io/agentic-access/streamrank-io-agentic-access.yml
summary_line: 14 operations
tags:
- Streaming
- Data
---
