---
acting_count: 0
action_class_counts:
  connected: 46
api_specs:
- filename: statshawk-ai-account-api-openapi.yml
  format: yaml
  label: Statshawk Account API
  slug: statshawk-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-account-api-openapi.yml
- filename: statshawk-ai-analysis-api-openapi.yml
  format: yaml
  label: Statshawk Analysis API
  slug: statshawk-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-analysis-api-openapi.yml
- filename: statshawk-ai-assets-api-openapi.yml
  format: yaml
  label: Statshawk Assets API
  slug: statshawk-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-assets-api-openapi.yml
- filename: statshawk-ai-competitions-api-openapi.yml
  format: yaml
  label: Statshawk Competitions API
  slug: statshawk-ai-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-competitions-api-openapi.yml
- filename: statshawk-ai-contests-api-openapi.yml
  format: yaml
  label: Statshawk Contests API
  slug: statshawk-ai-contests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-contests-api-openapi.yml
- filename: statshawk-ai-persons-api-openapi.yml
  format: yaml
  label: Statshawk Persons API
  slug: statshawk-ai-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-persons-api-openapi.yml
- filename: statshawk-ai-teams-api-openapi.yml
  format: yaml
  label: Statshawk Teams API
  slug: statshawk-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statshawk-ai/openapi/statshawk-ai-teams-api-openapi.yml
consequence_counts:
  read: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Statshawk Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 46
overview: 'Statshawk exposes 46 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Statshawk
provider_slug: statshawk-ai
slug: statshawk-ai-agentic-access
source_filename: statshawk-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/statshawk-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 46\n  by_consequence:\n    read: 46\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/usage\n  method: get\n  operationId: get_v1_account_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analysis/compare-teams\n  method: get\n  operationId: get_v1_analysis_compare_teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analysis/player-prop\n\
  \  method: get\n  operationId: get_v1_analysis_player_prop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analysis/stat-board\n  method: get\n  operationId: get_v1_analysis_stat_board\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/team-logo/{team_id}\n  method: get\n  operationId: get_v1_assets_team_logo_team_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions\n  method: get\n  operationId: get_v1_competitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}\n  method: get\n  operationId: get_v1_competitions_comp\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/capabilities\n  method: get\n  operationId: get_v1_competitions_comp_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions\n  method: get\n  operationId: get_v1_competitions_comp_editions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}\n  method: get\n  operationId: get_v1_competitions_comp_editions_year\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/contests\n  method: get\n\
  \  operationId: get_v1_competitions_comp_editions_year_contests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/games\n  method: get\n  operationId: get_v1_competitions_comp_editions_year_games\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/matchups\n  method: get\n  operationId: get_v1_competitions_comp_editions_year_matchups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/standings\n  method: get\n  operationId: get_v1_competitions_comp_editions_year_standings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/standings/{table}\n  method: get\n  operationId: get_v1_competitions_comp_editions_year_standings_table\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/editions/{year}/teams\n  method: get\n  operationId: get_v1_competitions_comp_editions_year_teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/standings\n  method: get\n  operationId: get_v1_competitions_comp_standings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions/{comp}/standings/{table}\n  method: get\n  operationId: get_v1_competitions_comp_standings_table\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}\n  method: get\n  operationId: get_v1_contests_contest_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/audit\n  method: get\n  operationId: get_v1_contests_contest_id_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/boxscore\n  method: get\n  operationId: get_v1_contests_contest_id_boxscore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/detail\n  method: get\n  operationId: get_v1_contests_contest_id_detail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/matchup\n  method: get\n  operationId: get_v1_contests_contest_id_matchup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/odds\n  method: get\n  operationId: get_v1_contests_contest_id_odds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/odds/history\n  method: get\n  operationId: get_v1_contests_contest_id_odds_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/odds/markets\n  method: get\n  operationId: get_v1_contests_contest_id_odds_markets\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/persons/{person_id}/stats/{measure_id}\n  method: get\n  operationId: get_v1_contests_contest_id_persons_person_id_stats_measure_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/persons/{person_id}/stats/{measure_id}/history\n  method: get\n  operationId: get_v1_contests_contest_id_persons_person_id_stats_measure_id_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contests/{contest_id}/play-by-play\n  method: get\n  operationId: get_v1_contests_contest_id_play_by_play\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons\n  method: get\n  operationId: get_v1_persons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}\n  method: get\n  operationId: get_v1_persons_person_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/appearances\n  method: get\n  operationId: get_v1_persons_person_id_appearances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/capabilities\n  method: get\n  operationId: get_v1_persons_person_id_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/persons/{person_id}/game-log\n  method: get\n  operationId: get_v1_persons_person_id_game_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/injuries\n  method: get\n  operationId: get_v1_persons_person_id_injuries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/memberships\n  method: get\n  operationId: get_v1_persons_person_id_memberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/odds\n  method: get\n  operationId: get_v1_persons_person_id_odds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/persons/{person_id}/odds/history\n  method: get\n  operationId: get_v1_persons_person_id_odds_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/overview\n  method: get\n  operationId: get_v1_persons_person_id_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/persons/{person_id}/stats\n  method: get\n  operationId: get_v1_persons_person_id_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams\n  method: get\n  operationId: get_v1_teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/teams/{team_id}\n  method: get\n  operationId: get_v1_teams_team_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team_id}/game-log\n  method: get\n  operationId: get_v1_teams_team_id_game_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team_id}/games\n  method: get\n  operationId: get_v1_teams_team_id_games\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team_id}/roster\n  method: get\n  operationId: get_v1_teams_team_id_roster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{team_id}/stats\n  method: get\n  operationId:\
  \ get_v1_teams_team_id_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/statshawk-ai/agentic-access/statshawk-ai-agentic-access.yml
summary_line: 46 operations
tags:
- Company
- Sports
- Statistics
- MCP
- Artificial Intelligence
---
