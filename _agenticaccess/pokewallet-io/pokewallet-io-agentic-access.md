---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 33
api_specs:
- filename: pokewallet-io-games-api-openapi.yml
  format: yaml
  label: PokéWallet Games API
  slug: pokewallet-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-games-api-openapi.yml
- filename: pokewallet-io-meta-api-openapi.yml
  format: yaml
  label: PokéWallet Meta API
  slug: pokewallet-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-meta-api-openapi.yml
- filename: pokewallet-io-onepiece-api-openapi.yml
  format: yaml
  label: PokéWallet Onepiece API
  slug: pokewallet-io-onepiece-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-onepiece-api-openapi.yml
- filename: pokewallet-io-pokemon-api-openapi.yml
  format: yaml
  label: PokéWallet Pokemon API
  slug: pokewallet-io-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-pokemon-api-openapi.yml
consequence_counts:
  read: 33
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PokéWallet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'PokéWallet exposes 36 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PokéWallet
provider_slug: pokewallet-io
slug: pokewallet-io-agentic-access
source_filename: pokewallet-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pokewallet-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 33\n    acting: 3\n  by_consequence:\n    read: 33\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games\n  method: get\n  operationId: listGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: pokemonSearch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets\n  method: get\n  operationId: pokemonListSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/trending\n  method: get\n  operationId: pokemonTrendingSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/{setCode}\n  method: get\n  operationId: pokemonGetSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sets/{setCode}/statistics\n  method: get\n  operationId: pokemonSetStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /sets/{setCode}/completion-value\n  method: get\n  operationId: pokemonSetCompletionValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prices/{setCode}\n  method: get\n  operationId: pokemonSetPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards\n  method: get\n  operationId: pokemonGetCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards\n  method: post\n  operationId: pokemonPostCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /cards/{id}\n  method: get\n  operationId: pokemonGetCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{id}/price-history\n  method: get\n  operationId: pokemonPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/top-cards\n  method: get\n  operationId: pokemonTopCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/search\n  method: get\n  operationId: opSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/sets\n  method: get\n  operationId: opListSets\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/sets/trending\n  method: get\n  operationId: opTrendingSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/sets/{set}\n  method: get\n  operationId: opGetSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/sets/{set}/statistics\n  method: get\n  operationId: opSetStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/sets/{set}/completion-value\n  method: get\n  operationId: opSetCompletionValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /op/cards\n  method: get\n  operationId: opGetCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/cards\n  method: post\n  operationId: opPostCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /op/cards/{id}\n  method: get\n  operationId: opGetCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/prices\n  method: get\n  operationId: opSetPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /op/analytics/top-cards\n\
  \  method: get\n  operationId: opTopCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/search\n  method: get\n  operationId: gameSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/sets\n  method: get\n  operationId: gameListSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/sets/trending\n  method: get\n  operationId: gameTrendingSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/sets/{set}\n  method: get\n  operationId: gameGetSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/sets/{set}/statistics\n  method: get\n  operationId: gameSetStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/sets/{set}/completion-value\n  method: get\n  operationId: gameSetCompletionValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/prices/{set}\n  method: get\n  operationId: gameSetPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/cards\n  method: get\n  operationId: gameGetCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/cards\n  method: post\n\
  \  operationId: gamePostCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{game}/cards/{id}\n  method: get\n  operationId: gameGetCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{game}/analytics/top-cards\n  method: get\n  operationId: gameTopCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pokewallet-io/agentic-access/pokewallet-io-agentic-access.yml
summary_line: 36 operations · 3 acting
tags:
- Company
- Trading Cards
- Pokemon
- Pricing Data
- Collectibles
- Games
- MCP
- Market Data
---
