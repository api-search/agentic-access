---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: leagueofspin-com-cities-api-openapi.yml
  format: yaml
  label: League of Spin Cities API
  slug: leagueofspin-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-cities-api-openapi.yml
- filename: leagueofspin-com-clubs-api-openapi.yml
  format: yaml
  label: League of Spin Clubs API
  slug: leagueofspin-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-clubs-api-openapi.yml
- filename: leagueofspin-com-leagues-api-openapi.yml
  format: yaml
  label: League of Spin Leagues API
  slug: leagueofspin-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-leagues-api-openapi.yml
- filename: leagueofspin-com-profile-api-openapi.yml
  format: yaml
  label: League of Spin Profile API
  slug: leagueofspin-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-profile-api-openapi.yml
- filename: leagueofspin-com-spots-api-openapi.yml
  format: yaml
  label: League of Spin Spots API
  slug: leagueofspin-com-spots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-spots-api-openapi.yml
- filename: leagueofspin-com-tournaments-api-openapi.yml
  format: yaml
  label: League of Spin Tournaments API
  slug: leagueofspin-com-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-tournaments-api-openapi.yml
- filename: leagueofspin-com-weather-api-openapi.yml
  format: yaml
  label: League of Spin Weather API
  slug: leagueofspin-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leagueofspin-com/openapi/leagueofspin-com-weather-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: League of Spin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'League of Spin exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: League of Spin
provider_slug: leagueofspin-com
slug: leagueofspin-com-agentic-access
source_filename: leagueofspin-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/leagueofspin-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/leagues\n  method: get\n  operationId: getLeagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/spots\n  method: get\n  operationId: getSpots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/spots/{id}\n  method: get\n  operationId: getSpotsById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather\n  method: get\n  operationId: getWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clubs\n  method: get\n  operationId: getClubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clubs/rankings\n  method: get\n  operationId: getClubsRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tournaments\n  method: get\n  operationId: getTournaments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tournaments/{id}\n\
  \  method: get\n  operationId: getTournamentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities/{citySlug}\n  method: get\n  operationId: getCitiesByCitySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/profile/{username}\n  method: get\n  operationId: getProfileByUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leagueofspin-com/agentic-access/leagueofspin-com-agentic-access.yml
summary_line: 10 operations
tags:
- Sports
- Community
- Mapping
- Table Tennis
- Open Data
---
