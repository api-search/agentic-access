---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: olympus-bets-com-best-bets-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Best Bets API
  slug: olympus-bets-com-best-bets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-best-bets-api-openapi.yml
- filename: olympus-bets-com-esports-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Esports API
  slug: olympus-bets-com-esports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-esports-api-openapi.yml
- filename: olympus-bets-com-performance-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Performance API
  slug: olympus-bets-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-performance-api-openapi.yml
- filename: olympus-bets-com-players-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Players API
  slug: olympus-bets-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-players-api-openapi.yml
- filename: olympus-bets-com-projections-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Projections API
  slug: olympus-bets-com-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-projections-api-openapi.yml
- filename: olympus-bets-com-schedules-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Schedules API
  slug: olympus-bets-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-schedules-api-openapi.yml
- filename: olympus-bets-com-teams-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Teams API
  slug: olympus-bets-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-teams-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Olympus Bets LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Olympus Bets LLC exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Olympus Bets LLC
provider_slug: olympus-bets-com
slug: olympus-bets-com-agentic-access
source_filename: olympus-bets-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/olympus-bets-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /webmcp/api/free-picks\n  method: get\n  operationId: getFreePicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/performance\n  method: get\n  operationId: getPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/history\n  method: get\n\
  \  operationId: getPickHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/schedule/nba/{date}\n  method: get\n  operationId: getNbaSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/schedule/cbb/{date}\n  method: get\n  operationId: getCbbSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/schedule/nhl/{date}\n  method: get\n  operationId: getNhlSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/nba/{team}\n  method: get\n  operationId: getNbaTeam\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/cbb\n  method: get\n  operationId: getCbbTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/nhl/{date}\n  method: get\n  operationId: getNhlTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/nfl\n  method: get\n  operationId: getNflTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/soccer/{league}\n  method: get\n  operationId: getSoccerTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /webmcp/api/players/nba/{team}\n  method: get\n  operationId: getNbaPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/players/cbb\n  method: get\n  operationId: getCbbPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/players/nhl/{date}\n  method: get\n  operationId: getNhlPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/players/nfl\n  method: get\n  operationId: getNflPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/teams/lol\n  method: get\n  operationId: getLolTeams\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webmcp/api/projections/wnba/{date}\n  method: get\n  operationId: getWnbaProjections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/olympus-bets-com/agentic-access/olympus-bets-com-agentic-access.yml
summary_line: 17 operations
tags:
- Sports Analytics
- Data
- Research
- Analytics
- Gaming
---
