---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: pokefocus-com-cards-api-openapi.yml
  format: yaml
  label: PokeFocus Cards API
  slug: pokefocus-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-cards-api-openapi.yml
- filename: pokefocus-com-market-pulse-api-openapi.yml
  format: yaml
  label: PokeFocus Market Pulse API
  slug: pokefocus-com-market-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-market-pulse-api-openapi.yml
- filename: pokefocus-com-sealed-api-openapi.yml
  format: yaml
  label: PokeFocus Sealed API
  slug: pokefocus-com-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-sealed-api-openapi.yml
- filename: pokefocus-com-sets-api-openapi.yml
  format: yaml
  label: PokeFocus Sets API
  slug: pokefocus-com-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokefocus-com/openapi/pokefocus-com-sets-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PokeFocus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'PokeFocus exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PokeFocus
provider_slug: pokefocus-com
slug: pokefocus-com-agentic-access
source_filename: pokefocus-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pokefocus-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/cards\n  method: get\n  operationId: searchCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cards/{card}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sets\n  method: get\n  operationId: searchSets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sets/{set}\n  method: get\n  operationId: getSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sealed\n  method: get\n  operationId: searchSealed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sealed/{product}\n  method: get\n  operationId: getSealedProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-pulse\n  method: get\n  operationId: getMarketPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pokefocus-com/agentic-access/pokefocus-com-agentic-access.yml
summary_line: 7 operations
tags:
- Pokemon
- Cards
- Market Data
- Pricing
- Artificial Intelligence
---
