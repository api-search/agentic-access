---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: gpuradar-io-account-api-openapi.yml
  format: yaml
  label: GPU Radar Account API
  slug: gpuradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-account-api-openapi.yml
- filename: gpuradar-io-games-api-openapi.yml
  format: yaml
  label: GPU Radar Games API
  slug: gpuradar-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-games-api-openapi.yml
- filename: gpuradar-io-gpus-api-openapi.yml
  format: yaml
  label: GPU Radar GPUs API
  slug: gpuradar-io-gpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-gpus-api-openapi.yml
- filename: gpuradar-io-offers-api-openapi.yml
  format: yaml
  label: GPU Radar Offers API
  slug: gpuradar-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-offers-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GPU Radar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'GPU Radar exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GPU Radar
provider_slug: gpuradar-io
slug: gpuradar-io-agentic-access
source_filename: gpuradar-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gpuradar-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/drops\n  method: get\n  operationId: recent_drops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/games\n  method: get\n  operationId: game_requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpus\n  method: get\n  operationId: find_gpus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpus/{slug}\n  method: get\n  operationId: get_gpu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpus/{slug}/games\n  method: get\n  operationId: what_it_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpus/{slug}/history\n  method: get\n  operationId: get_price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets\n  method: get\n  operationId: list_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watchlist\n  method: get\n  operationId: my_watchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gpuradar-io/agentic-access/gpuradar-io-agentic-access.yml
summary_line: 9 operations
tags:
- GPU
- Graphics Cards
- Price Comparison
- Price Tracking
- E-Commerce
- Hardware
- MCP
- Webhook
- Price Alerts
---
