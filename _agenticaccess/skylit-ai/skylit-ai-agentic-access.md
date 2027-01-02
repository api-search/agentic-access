---
acting_count: 0
action_class_counts:
  connected: 24
api_specs:
- filename: skylit-ai-account-api-openapi.yml
  format: yaml
  label: Skylit Account API
  slug: skylit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-account-api-openapi.yml
- filename: skylit-ai-heatmap-api-openapi.yml
  format: yaml
  label: Skylit Heatmap API
  slug: skylit-ai-heatmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-heatmap-api-openapi.yml
- filename: skylit-ai-meta-api-openapi.yml
  format: yaml
  label: Skylit Meta API
  slug: skylit-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-meta-api-openapi.yml
- filename: skylit-ai-tempest-api-openapi.yml
  format: yaml
  label: Skylit Tempest API
  slug: skylit-ai-tempest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-tempest-api-openapi.yml
consequence_counts:
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Skylit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Skylit exposes 24 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Skylit
provider_slug: skylit-ai
slug: skylit-ai-agentic-access
source_filename: skylit-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/skylit-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 24\n  by_consequence:\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/heatmap\n  method: get\n  operationId: getHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/historical\n  method: get\n  operationId: getHistoricalHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/historical/range\n  method: get\n  operationId: getHistoricalRange\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stream\n  method: get\n  operationId: streamHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gex/levels\n  method: get\n  operationId: getLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats/daily\n  method: get\n  operationId: getDailyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/symbols\n  method: get\n  operationId: listSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/iv\n  method: get\n  operationId: getVolIv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/term\n  method: get\n  operationId: getVolTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/cones\n  method: get\n  operationId: getVolCones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/sigma\n  method: get\n  operationId: getVolSigma\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/vol/surface\n  method: get\n  operationId: getVolSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/tilt\n  method: get\n  operationId: getVolTilt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/events\n  method: get\n  operationId: getVolEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/snapshot\n  method: get\n  operationId: getVolSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/market\n  method: get\n  operationId: getVolMarket\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/screener\n  method: get\n  operationId: getVolScreener\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/history\n  method: get\n  operationId: getVolHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/derived\n  method: get\n  operationId: getVolDerived\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/status\n  method: get\n  operationId: getVolStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/symbols\n \
  \ method: get\n  operationId: listVolSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vol/stream\n  method: get\n  operationId: streamVol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skylit-ai/agentic-access/skylit-ai-agentic-access.yml
summary_line: 24 operations
tags:
- Fintech
- Artificial Intelligence
- Trading
- Market Data
- Platform
---
