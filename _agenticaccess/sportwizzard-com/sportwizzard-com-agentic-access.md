---
acting_count: 0
action_class_counts:
  connected: 29
api_specs:
- filename: sportwizzard-com-account-api-openapi.yml
  format: yaml
  label: SportWizzard Account API
  slug: sportwizzard-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-account-api-openapi.yml
- filename: sportwizzard-com-edges-arbitrage-api-openapi.yml
  format: yaml
  label: SportWizzard Edges & Arbitrage API
  slug: sportwizzard-com-edges-arbitrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-edges-arbitrage-api-openapi.yml
- filename: sportwizzard-com-events-api-openapi.yml
  format: yaml
  label: SportWizzard Events API
  slug: sportwizzard-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-events-api-openapi.yml
- filename: sportwizzard-com-historical-api-openapi.yml
  format: yaml
  label: SportWizzard Historical API
  slug: sportwizzard-com-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-historical-api-openapi.yml
- filename: sportwizzard-com-odds-api-openapi.yml
  format: yaml
  label: SportWizzard Odds API
  slug: sportwizzard-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-odds-api-openapi.yml
- filename: sportwizzard-com-players-competitors-api-openapi.yml
  format: yaml
  label: SportWizzard Players & Competitors API
  slug: sportwizzard-com-players-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-players-competitors-api-openapi.yml
- filename: sportwizzard-com-reference-api-openapi.yml
  format: yaml
  label: SportWizzard Reference API
  slug: sportwizzard-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-reference-api-openapi.yml
- filename: sportwizzard-com-snapshot-api-openapi.yml
  format: yaml
  label: SportWizzard Snapshot API
  slug: sportwizzard-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-snapshot-api-openapi.yml
- filename: sportwizzard-com-stats-api-openapi.yml
  format: yaml
  label: SportWizzard Stats API
  slug: sportwizzard-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportwizzard-com/openapi/sportwizzard-com-stats-api-openapi.yml
consequence_counts:
  read: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SportWizzard Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'SportWizzard exposes 29 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SportWizzard
provider_slug: sportwizzard-com
slug: sportwizzard-com-agentic-access
source_filename: sportwizzard-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sportwizzard-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 29\n  by_consequence:\n    read: 29\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/events\n  method: get\n  operationId: events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/active\n  method: get\n  operationId: eventsActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{id}\n  method: get\n  operationId: event\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{eventId}/odds\n  method: get\n  operationId: eventOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{id}/stats\n  method: get\n  operationId: eventStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/odds\n  method: get\n  operationId: odds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/odds/updated\n  method: get\n  operationId: oddsUpdated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/players/{playerId}/odds\n  method: get\n  operationId: playerOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitors/{competitorId}/odds\n  method: get\n  operationId: competitorOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/snapshot\n  method: get\n  operationId: snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/players/{id}/stats\n  method: get\n  operationId: playerStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitors/{id}/stats\n  method: get\n  operationId: competitorStats\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/players\n  method: get\n  operationId: statsPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/historical/odds\n  method: get\n  operationId: historicalOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/historical/arbitrage\n  method: get\n  operationId: historicalArbitrage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/edges\n  method: get\n  operationId: edges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/arbitrage\n  method: get\n  operationId: arbitrage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/players\n  method: get\n  operationId: players\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/players/{id}\n  method: get\n  operationId: player\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitors\n  method: get\n  operationId: competitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitors/{id}\n  method: get\n  operationId: competitor\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/competitions\n  method: get\n  operationId: competitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/seasons\n  method: get\n  operationId: seasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/source-references/lookup\n  method: get\n  operationId: lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sportsbooks\n  method: get\n  operationId: sportsbooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets\n\
  \  method: get\n  operationId: markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/active\n  method: get\n  operationId: marketsActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/usage\n  method: get\n  operationId: accountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sportwizzard-com/agentic-access/sportwizzard-com-agentic-access.yml
summary_line: 29 operations
tags:
- Company
- Sports
- Betting
- Data
- DFS
---
