---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: memepad-lol-coins-api-openapi.yml
  format: yaml
  label: memepad Coins API
  slug: memepad-lol-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memepad-lol/openapi/memepad-lol-coins-api-openapi.yml
- filename: memepad-lol-creators-api-openapi.yml
  format: yaml
  label: memepad Creators API
  slug: memepad-lol-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memepad-lol/openapi/memepad-lol-creators-api-openapi.yml
- filename: memepad-lol-live-api-openapi.yml
  format: yaml
  label: memepad Live API
  slug: memepad-lol-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memepad-lol/openapi/memepad-lol-live-api-openapi.yml
- filename: memepad-lol-mpad-api-openapi.yml
  format: yaml
  label: memepad Mpad API
  slug: memepad-lol-mpad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memepad-lol/openapi/memepad-lol-mpad-api-openapi.yml
- filename: memepad-lol-platform-api-openapi.yml
  format: yaml
  label: memepad Platform API
  slug: memepad-lol-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memepad-lol/openapi/memepad-lol-platform-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: memepad Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'memepad exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: memepad
provider_slug: memepad-lol
slug: memepad-lol-agentic-access
source_filename: memepad-lol-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/memepad-lol-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/coins\n  method: get\n  operationId: search_coins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coins/{mint}\n  method: get\n  operationId: get_coin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coins/{mint}/candles\n  method: get\n  operationId: get_candles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coins/{mint}/trades\n  method: get\n  operationId: get_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coins/{mint}/holders\n  method: get\n  operationId: get_holders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/live\n  method: get\n  operationId: get_live_streams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{wallet}\n  method: get\n  operationId: get_creator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/mpad\n  method: get\n  operationId: get_mpad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platform\n  method: get\n  operationId: get_platform_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/memepad-lol/agentic-access/memepad-lol-agentic-access.yml
summary_line: 9 operations
tags:
- Memecoin
- Launchpad
- Cryptocurrency
- South Korea
- Non-Custodial
---
