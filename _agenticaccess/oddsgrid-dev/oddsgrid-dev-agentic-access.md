---
acting_count: 0
action_class_counts:
  connected: 27
api_specs:
- filename: oddsgrid-dev-account-api-openapi.yml
  format: yaml
  label: OddsGrid Account API
  slug: oddsgrid-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-account-api-openapi.yml
- filename: oddsgrid-dev-core-api-openapi.yml
  format: yaml
  label: OddsGrid Core API
  slug: oddsgrid-dev-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-core-api-openapi.yml
- filename: oddsgrid-dev-football-database-api-openapi.yml
  format: yaml
  label: OddsGrid Football database API
  slug: oddsgrid-dev-football-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-football-database-api-openapi.yml
- filename: oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Multi-bookmaker odds API
  slug: oddsgrid-dev-multi-bookmaker-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-multi-bookmaker-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-api-openapi.yml
  format: yaml
  label: OddsGrid Odds API
  slug: oddsgrid-dev-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-api-openapi.yml
- filename: oddsgrid-dev-odds-history-api-openapi.yml
  format: yaml
  label: OddsGrid Odds history API
  slug: oddsgrid-dev-odds-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-odds-history-api-openapi.yml
- filename: oddsgrid-dev-public-api-openapi.yml
  format: yaml
  label: OddsGrid Public API
  slug: oddsgrid-dev-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-public-api-openapi.yml
- filename: oddsgrid-dev-statistics-api-openapi.yml
  format: yaml
  label: OddsGrid Statistics API
  slug: oddsgrid-dev-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsgrid-dev/openapi/oddsgrid-dev-statistics-api-openapi.yml
consequence_counts:
  read: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OddsGrid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'OddsGrid exposes 27 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OddsGrid
provider_slug: oddsgrid-dev
slug: oddsgrid-dev-agentic-access
source_filename: oddsgrid-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/oddsgrid-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 27\n  by_consequence:\n    read: 27\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/sports\n  method: get\n  operationId: listSports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leagues\n  method: get\n  operationId: listLeagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds\n  method: get\n  operationId: getOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/live\n  method: get\n  operationId: getLiveOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/closing\n  method: get\n  operationId: getClosingOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/history\n  method: get\n  operationId: getOddsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/archive\n\
  \  method: get\n  operationId: getOddsArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/bookmakers\n  method: get\n  operationId: getBookmakerOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/bookmakers/archive\n  method: get\n  operationId: getBookmakerArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds/compare\n  method: get\n  operationId: compareOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats/events\n  method: get\n  operationId: listStatsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats/match\n  method: get\n  operationId: getStatsMatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats/h2h\n  method: get\n  operationId: getStatsH2h\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/matches\n  method: get\n  operationId: listFootballMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/match\n  method: get\n  operationId: getFootballMatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/lineups\n  method: get\n\
  \  operationId: getFootballLineups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/players\n  method: get\n  operationId: getFootballPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/standings\n  method: get\n  operationId: getFootballStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/team-season\n  method: get\n  operationId: getFootballTeamSeason\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/player-seasons\n  method: get\n  operationId: getFootballPlayerSeasons\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/injuries\n  method: get\n  operationId: listFootballInjuries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/top-players\n  method: get\n  operationId: getFootballTopPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/football/competitions\n  method: get\n  operationId: listFootballCompetitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample\n  method: get\n  operationId: getSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oddsgrid-dev/agentic-access/oddsgrid-dev-agentic-access.yml
summary_line: 27 operations
tags:
- Company
- Football
- Odds
- Data
---
