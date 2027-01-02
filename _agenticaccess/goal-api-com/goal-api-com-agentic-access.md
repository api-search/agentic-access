---
acting_count: 0
action_class_counts:
  connected: 71
api_specs:
- filename: goal-api-com-coaches-api-openapi.yml
  format: yaml
  label: GOAL API Coaches API
  slug: goal-api-com-coaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-coaches-api-openapi.yml
- filename: goal-api-com-countries-api-openapi.yml
  format: yaml
  label: GOAL API Countries API
  slug: goal-api-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-countries-api-openapi.yml
- filename: goal-api-com-fixtures-api-openapi.yml
  format: yaml
  label: GOAL API Fixtures API
  slug: goal-api-com-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-fixtures-api-openapi.yml
- filename: goal-api-com-head-to-head-api-openapi.yml
  format: yaml
  label: GOAL API Head to head API
  slug: goal-api-com-head-to-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-head-to-head-api-openapi.yml
- filename: goal-api-com-leagues-api-openapi.yml
  format: yaml
  label: GOAL API Leagues API
  slug: goal-api-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-leagues-api-openapi.yml
- filename: goal-api-com-news-api-openapi.yml
  format: yaml
  label: GOAL API News API
  slug: goal-api-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-news-api-openapi.yml
- filename: goal-api-com-odds-api-openapi.yml
  format: yaml
  label: GOAL API Odds API
  slug: goal-api-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-odds-api-openapi.yml
- filename: goal-api-com-players-api-openapi.yml
  format: yaml
  label: GOAL API Players API
  slug: goal-api-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-players-api-openapi.yml
- filename: goal-api-com-predictions-api-openapi.yml
  format: yaml
  label: GOAL API Predictions API
  slug: goal-api-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-predictions-api-openapi.yml
- filename: goal-api-com-results-api-openapi.yml
  format: yaml
  label: GOAL API Results API
  slug: goal-api-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-results-api-openapi.yml
- filename: goal-api-com-standings-api-openapi.yml
  format: yaml
  label: GOAL API Standings API
  slug: goal-api-com-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-standings-api-openapi.yml
- filename: goal-api-com-teams-api-openapi.yml
  format: yaml
  label: GOAL API Teams API
  slug: goal-api-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-teams-api-openapi.yml
- filename: goal-api-com-videos-api-openapi.yml
  format: yaml
  label: GOAL API Videos API
  slug: goal-api-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-videos-api-openapi.yml
consequence_counts:
  read: 71
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GOAL API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 71
overview: 'GOAL API exposes 71 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 71 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GOAL API
provider_slug: goal-api-com
slug: goal-api-com-agentic-access
source_filename: goal-api-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/goal-api-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 71\n  by_consequence:\n    read: 71\n  human_in_the_loop_required: 0\noperations:\n- path: /countries\n  method: get\n  operationId: getCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries/{id}\n  method: get\n  operationId: getCountriesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries/{id}/leagues\n  method: get\n  operationId: getCountriesByIdLeagues\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues\n  method: get\n  operationId: getLeagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/{id}\n  method: get\n  operationId: getLeaguesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/{id}/teams\n  method: get\n  operationId: getLeaguesByIdTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/{id}/standings\n  method: get\n  operationId: getLeaguesByIdStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /leagues/{id}/fixtures\n  method: get\n  operationId: getLeaguesByIdFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/{id}/top-scorers\n  method: get\n  operationId: getLeaguesByIdTopScorers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/{id}/results\n  method: get\n  operationId: getLeaguesByIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}\n  method: get\n  operationId: getTeamsById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/players\n  method: get\n  operationId: getTeamsByIdPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/fixtures\n  method: get\n  operationId: getTeamsByIdFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/results\n  method: get\n  operationId: getTeamsByIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/upcoming\n  method: get\n  operationId: getTeamsByIdUpcoming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /teams/{id}/statistics\n  method: get\n  operationId: getTeamsByIdStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures\n  method: get\n  operationId: getFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/live\n  method: get\n  operationId: getFixturesLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/date/{date}\n  method: get\n  operationId: getFixturesDateByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}\n  method: get\n  operationId: getFixturesById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/events\n  method: get\n  operationId: getFixturesByIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/lineups\n  method: get\n  operationId: getFixturesByIdLineups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/statistics\n  method: get\n  operationId: getFixturesByIdStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/cards\n  method: get\n  operationId: getFixturesByIdCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/substitutions\n  method: get\n  operationId: getFixturesByIdSubstitutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/odds\n  method: get\n  operationId: getFixturesByIdOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/live-odds\n  method: get\n  operationId: getFixturesByIdLiveOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/{id}/predictions\n  method: get\n  operationId: getFixturesByIdPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /fixtures/{id}/commentary\n  method: get\n  operationId: getFixturesByIdCommentary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/stats\n  method: get\n  operationId: getResultsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/today\n  method: get\n  operationId: getResultsToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/yesterday\n  method: get\n  operationId: getResultsYesterday\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/high-scoring\n  method: get\n  operationId: getResultsHighScoring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/date/{date}\n  method: get\n  operationId: getResultsDateByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/league/{leagueId}\n  method: get\n  operationId: getResultsLeagueByLeagueId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/team/{teamId}\n  method: get\n  operationId: getResultsTeamByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /players\n  method: get\n  operationId: getPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/search\n  method: get\n  operationId: getPlayersSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/compare\n  method: get\n  operationId: getPlayersCompare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/top/{stat}\n  method: get\n  operationId: getPlayersTopByStat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/{id}\n  method: get\n  operationId: getPlayersById\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/{id}/statistics\n  method: get\n  operationId: getPlayersByIdStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coaches\n  method: get\n  operationId: getCoaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coaches/search\n  method: get\n  operationId: getCoachesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coaches/country/{country}\n  method: get\n  operationId: getCoachesCountryByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /coaches/team/{teamId}\n  method: get\n  operationId: getCoachesTeamByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coaches/{id}\n  method: get\n  operationId: getCoachesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}\n  method: get\n  operationId: getStandingsByLeagueId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}/home\n  method: get\n  operationId: getStandingsByLeagueIdHome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}/away\n  method: get\n  operationId: getStandingsByLeagueIdAway\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}/form\n  method: get\n  operationId: getStandingsByLeagueIdForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}/zones\n  method: get\n  operationId: getStandingsByLeagueIdZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /standings/{leagueId}/team/{teamId}\n  method: get\n  operationId: getStandingsByLeagueIdTeamByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h2h/{team1Id}/{team2Id}\n  method: get\n  operationId: getH2hByTeam1IdByTeam2Id\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h2h/{team1Id}/{team2Id}/direct\n  method: get\n  operationId: getH2hByTeam1IdByTeam2IdDirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /h2h/{team1Id}/{team2Id}/stats\n  method: get\n  operationId: getH2hByTeam1IdByTeam2IdStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: get\n  operationId: getVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/recent\n  method: get\n  operationId: getVideosRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /videos/match/{matchId}\n  method: get\n  operationId: getVideosMatchByMatchId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/league/{leagueId}\n  method: get\n  operationId: getVideosLeagueByLeagueId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/date/{date}\n  method: get\n  operationId: getVideosDateByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/match/{matchId}\n  method: get\n  operationId: getNewsMatchByMatchId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/team/{teamId}\n  method: get\n  operationId: getNewsTeamByTeamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/league/{leagueId}\n  method: get\n  operationId: getNewsLeagueByLeagueId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/{id}\n  method: get\n  operationId: getNewsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /odds\n  method: get\n  operationId: getOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /odds/bookmakers\n  method: get\n  operationId: getOddsBookmakers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /predictions\n  method: get\n  operationId: getPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/goal-api-com/agentic-access/goal-api-com-agentic-access.yml
summary_line: 71 operations
tags:
- Company
- Sports
- Data
- Football
---
