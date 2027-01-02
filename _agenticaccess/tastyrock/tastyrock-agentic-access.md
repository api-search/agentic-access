---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: tastyrock-items-api-openapi.yml
  format: yaml
  label: TastyRock Items API
  slug: tastyrock-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-items-api-openapi.yml
- filename: tastyrock-market-api-openapi.yml
  format: yaml
  label: TastyRock Market API
  slug: tastyrock-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-market-api-openapi.yml
- filename: tastyrock-stores-api-openapi.yml
  format: yaml
  label: TastyRock Stores API
  slug: tastyrock-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tastyrock/openapi/tastyrock-stores-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TastyRock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'TastyRock exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TastyRock
provider_slug: tastyrock
slug: tastyrock-agentic-access
source_filename: tastyrock-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/tastyrock-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/prices/{appid}\n  method: get\n  operationId: priceList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/listings/{appid}\n  method: get\n  operationId: listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/catalog\n  method: get\n  operationId:\
  \ catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/catalog/games\n  method: get\n  operationId: catalogGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/items/{appid}/{market_hash_name}\n  method: get\n  operationId: item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/items/{appid}/{market_hash_name}/history\n  method: get\n  operationId: itemHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/sitemap/catalog\n  method: get\n  operationId: itemNames\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/items\n  method: get\n  operationId: itemsOnSale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/stores\n  method: get\n  operationId: stores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/stores/{store_id}\n  method: get\n  operationId: store\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/stores/{store_id}/activity\n  method: get\n  operationId: storeActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/games\n\
  \  method: get\n  operationId: games\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/market-report\n  method: get\n  operationId: marketReportMonths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/market-report/{month}\n  method: get\n  operationId: marketReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/race\n  method: get\n  operationId: race\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/race/archive\n  method: get\n  operationId: raceArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/seller_terms\n  method: get\n  operationId: sellerTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tastyrock/agentic-access/tastyrock-agentic-access.yml
summary_line: 17 operations
tags:
- Marketplace
- Steam
- P2P
- Music
- Recording
---
