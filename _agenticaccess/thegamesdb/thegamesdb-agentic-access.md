---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: thegamesdb-developers-api-openapi.yml
  format: yaml
  label: TheGamesDB Developers API
  slug: thegamesdb-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-developers-api-openapi.yml
- filename: thegamesdb-games-api-openapi.yml
  format: yaml
  label: TheGamesDB Games API
  slug: thegamesdb-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-games-api-openapi.yml
- filename: thegamesdb-genres-api-openapi.yml
  format: yaml
  label: TheGamesDB Genres API
  slug: thegamesdb-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-genres-api-openapi.yml
- filename: thegamesdb-platforms-api-openapi.yml
  format: yaml
  label: TheGamesDB Platforms API
  slug: thegamesdb-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-platforms-api-openapi.yml
- filename: thegamesdb-publishers-api-openapi.yml
  format: yaml
  label: TheGamesDB Publishers API
  slug: thegamesdb-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-publishers-api-openapi.yml
- filename: thegamesdb-countries-api-openapi.yml
  format: yaml
  label: TheGamesDB Countries API
  slug: thegamesdb-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-countries-api-openapi.yml
- filename: thegamesdb-regions-api-openapi.yml
  format: yaml
  label: TheGamesDB Regions API
  slug: thegamesdb-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-regions-api-openapi.yml
- filename: thegamesdb-utility-api-openapi.yml
  format: yaml
  label: TheGamesDB Utility API
  slug: thegamesdb-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegamesdb/openapi/thegamesdb-utility-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TheGamesDB Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'TheGamesDB exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TheGamesDB
provider_slug: thegamesdb
slug: thegamesdb-agentic-access
source_filename: thegamesdb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/thegamesdb-openapi.yaml, openapi/thegamesdb-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/Games/ByGameID\n  method: get\n  operationId: GamesByGameID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/ByGameName\n  method: get\n  operationId: GamesByGameName_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/Games/ByGameName\n\
  \  method: get\n  operationId: GamesByGameName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/ByPlatformID\n  method: get\n  operationId: GamesByPlatformID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/Images\n  method: get\n  operationId: GamesImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/Updates\n  method: get\n  operationId: GamesUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms\n  method: get\n  operationId: Platforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/ByPlatformID\n  method: get\n  operationId: PlatformsByPlatformID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/ByPlatformName\n  method: get\n  operationId: PlatformsByPlatformName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/Images\n  method: get\n  operationId: PlatformsImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Genres\n  method: get\n  operationId: Genres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Developers\n  method: get\n\
  \  operationId: Developers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Publishers\n  method: get\n  operationId: Publishers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/ByGameID\n  method: get\n  operationId: gamesByGameID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/ByGameName\n  method: get\n  operationId: gamesByGameNameV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.1/Games/ByGameName\n  method: get\n  operationId: gamesByGameName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/ByPlatformID\n  method: get\n  operationId: gamesByPlatformID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/Images\n  method: get\n  operationId: gamesImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Games/Updates\n  method: get\n  operationId: gamesUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms\n  method: get\n  operationId: platforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/ByPlatformID\n  method: get\n  operationId: platformsByPlatformID\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/ByPlatformName\n  method: get\n  operationId: platformsByPlatformName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Platforms/Images\n  method: get\n  operationId: platformsImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Genres\n  method: get\n  operationId: genres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/Developers\n  method: get\n  operationId: developers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/Publishers\n  method: get\n  operationId: publishers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thegamesdb/agentic-access/thegamesdb-agentic-access.yml
summary_line: 26 operations
tags:
- Database
- Gaming
- Video Games
- Metadata
- Artwork
---
