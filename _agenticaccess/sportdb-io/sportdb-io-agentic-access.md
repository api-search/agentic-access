---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 57
api_specs:
- filename: sportdb-io-ai-agents-api-openapi.yml
  format: yaml
  label: sportdb.io AI agents API
  slug: sportdb-io-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-ai-agents-api-openapi.yml
- filename: sportdb-io-analytics-api-openapi.yml
  format: yaml
  label: sportdb.io Analytics API
  slug: sportdb-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-analytics-api-openapi.yml
- filename: sportdb-io-data-api-openapi.yml
  format: yaml
  label: sportdb.io Data API
  slug: sportdb-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-data-api-openapi.yml
- filename: sportdb-io-hierarchy-api-openapi.yml
  format: yaml
  label: sportdb.io Hierarchy API
  slug: sportdb-io-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-hierarchy-api-openapi.yml
- filename: sportdb-io-matches-api-openapi.yml
  format: yaml
  label: sportdb.io Matches API
  slug: sportdb-io-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-matches-api-openapi.yml
- filename: sportdb-io-meta-api-openapi.yml
  format: yaml
  label: sportdb.io Meta API
  slug: sportdb-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-meta-api-openapi.yml
- filename: sportdb-io-odds-api-openapi.yml
  format: yaml
  label: sportdb.io Odds API
  slug: sportdb-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-odds-api-openapi.yml
- filename: sportdb-io-players-clubs-api-openapi.yml
  format: yaml
  label: sportdb.io Players & clubs API
  slug: sportdb-io-players-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-players-clubs-api-openapi.yml
- filename: sportdb-io-signals-api-openapi.yml
  format: yaml
  label: sportdb.io Signals API
  slug: sportdb-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-signals-api-openapi.yml
consequence_counts:
  read: 57
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: sportdb.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'sportdb.io exposes 58 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 57 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: sportdb.io
provider_slug: sportdb-io
slug: sportdb-io-agentic-access
source_filename: sportdb-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/sportdb-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 57\n    acting: 1\n  by_consequence:\n    read: 57\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sports\n  method: get\n  operationId: listSports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books\n  method: get\n  operationId: listBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures\n  method: get\n  operationId: listFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/rounds\n  method: get\n  operationId: listRounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/scores\n \
  \ method: get\n  operationId: listScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/scores/live\n  method: get\n  operationId: listLiveScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/stream\n  method: get\n  operationId: streamLiveScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/odds\n  method: get\n  operationId: listOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/odds/{fixture}\n  method: get\n  operationId: getFixtureOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/odds/{fixture}/history\n  method: get\n  operationId: getFixtureOddsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/odds/{fixture}/ohlc\n  method: get\n  operationId: getFixtureOddsOhlc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/odds/{fixture}/closing\n  method: get\n  operationId: getFixtureClosingLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/value\n  method: get\n  operationId: listValueBets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/arbs\n\
  \  method: get\n  operationId: listArbs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/drops\n  method: get\n  operationId: listDroppingOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/predictions\n  method: get\n  operationId: listPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/leagues\n  method: get\n  operationId: listLeagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/standings/{tournament}\n  method: get\n  operationId: getStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/lineups\n  method: get\n  operationId: getFixtureLineups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/stats\n  method: get\n  operationId: getFixtureStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/events\n  method: get\n  operationId: getFixtureEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/rankings\n  method: get\n  operationId: listRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /{sport}/fixtures/{fixture}/broadcasts\n  method: get\n  operationId: getFixtureBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/broadcasts\n  method: get\n  operationId: listBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/broadcasts/channels\n  method: get\n  operationId: listBroadcastChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/boxscore\n  method: get\n  operationId: getFixtureBoxscore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/h2h\n  method: get\n\
  \  operationId: getFixtureH2h\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/h2h\n  method: get\n  operationId: getH2h\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/xg\n  method: get\n  operationId: getFixtureXg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/momentum\n  method: get\n  operationId: getFixtureMomentum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/{fixture}/win-probability\n  method: get\n  operationId: getFixtureWinProbability\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/teams/{id}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/teams/search/{term}\n  method: get\n  operationId: searchTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/fixtures/headtohead\n  method: get\n  operationId: getHeadToHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/live\n  method: get\n  operationId: listLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/countries\n\
  \  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/{country}\n  method: get\n  operationId: listCompetitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/{country}/{competition}\n  method: get\n  operationId: listSeasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/{country}/{competition}/{season}/standings\n  method: get\n  operationId: getSeasonStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}\n  method: get\n  operationId: getMatch\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/lineups\n  method: get\n  operationId: getMatchLineups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/stats\n  method: get\n  operationId: getMatchStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/events\n  method: get\n  operationId: getMatchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/xg\n  method: get\n  operationId: getMatchXg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/momentum\n\
  \  method: get\n  operationId: getMatchMomentum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/broadcasts\n  method: get\n  operationId: getMatchBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/win-probability\n  method: get\n  operationId: getMatchWinProbability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/{id}/h2h\n  method: get\n  operationId: getMatchH2h\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/search/{term}\n  method: get\n  operationId: searchPlayers\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/{id}\n  method: get\n  operationId: getPlayer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/players/search/{term}\n  method: get\n  operationId: searchSportPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{sport}/players/{id}\n  method: get\n  operationId: getSportPlayer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clubs/search/{term}\n  method: get\n  operationId: searchClubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clubs/{id}\n\
  \  method: get\n  operationId: getClub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sportdb-io/agentic-access/sportdb-io-agentic-access.yml
summary_line: 58 operations · 1 acting
tags:
- Company
- Sports
- Data
- API
- Odds
---
