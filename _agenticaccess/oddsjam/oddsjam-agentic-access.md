---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 36
api_specs:
- filename: oddsjam-fixtures-api-openapi.yml
  format: yaml
  label: OddsJam Fixtures API
  slug: oddsjam-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-fixtures-api-openapi.yml
- filename: oddsjam-futures-api-openapi.yml
  format: yaml
  label: OddsJam Futures API
  slug: oddsjam-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-futures-api-openapi.yml
- filename: oddsjam-grader-api-openapi.yml
  format: yaml
  label: OddsJam Grader API
  slug: oddsjam-grader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-grader-api-openapi.yml
- filename: oddsjam-injuries-api-openapi.yml
  format: yaml
  label: OddsJam Injuries API
  slug: oddsjam-injuries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-injuries-api-openapi.yml
- filename: oddsjam-leagues-api-openapi.yml
  format: yaml
  label: OddsJam Leagues API
  slug: oddsjam-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-leagues-api-openapi.yml
- filename: oddsjam-markets-api-openapi.yml
  format: yaml
  label: OddsJam Markets API
  slug: oddsjam-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-markets-api-openapi.yml
- filename: oddsjam-players-api-openapi.yml
  format: yaml
  label: OddsJam Players API
  slug: oddsjam-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-players-api-openapi.yml
- filename: oddsjam-sports-api-openapi.yml
  format: yaml
  label: OddsJam Sports API
  slug: oddsjam-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-sports-api-openapi.yml
- filename: oddsjam-sportsbooks-api-openapi.yml
  format: yaml
  label: OddsJam Sportsbooks API
  slug: oddsjam-sportsbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-sportsbooks-api-openapi.yml
- filename: oddsjam-streaming-api-openapi.yml
  format: yaml
  label: OddsJam Streaming API
  slug: oddsjam-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-streaming-api-openapi.yml
- filename: oddsjam-teams-api-openapi.yml
  format: yaml
  label: OddsJam Teams API
  slug: oddsjam-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-teams-api-openapi.yml
- filename: oddsjam-tournaments-api-openapi.yml
  format: yaml
  label: OddsJam Tournaments API
  slug: oddsjam-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-tournaments-api-openapi.yml
consequence_counts:
  read: 36
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: OddsJam Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /fixtures/results/queue/stop
operation_count: 38
overview: 'OddsJam exposes 38 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OddsJam
provider_slug: oddsjam
slug: oddsjam-agentic-access
source_filename: oddsjam-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/oddsjam-fixtures-api-openapi.yml, openapi/oddsjam-futures-api-openapi.yml, openapi/oddsjam-grader-api-openapi.yml,\n  openapi/oddsjam-injuries-api-openapi.yml, openapi/oddsjam-leagues-api-openapi.yml, openapi/oddsjam-markets-api-openapi.yml,\n  openapi/oddsjam-players-api-openapi.yml, openapi/oddsjam-sports-api-openapi.yml, openapi/oddsjam-sportsbooks-api-openapi.yml,\n  openapi/oddsjam-streaming-api-openapi.yml, openapi/oddsjam-teams-api-openapi.yml, openapi/oddsjam-tournaments-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 36\n    acting: 2\n  by_consequence:\n    read: 36\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required:\
  \ 1\noperations:\n- path: /fixtures\n  method: get\n  operationId: getFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/active\n  method: get\n  operationId: getFixturesActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/odds\n  method: get\n  operationId: getFixturesOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/odds/historical\n  method: get\n  operationId: getFixturesOddsHistorical\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/results\n  method: get\n  operationId: getFixturesResults\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/results/head-to-head\n  method: get\n  operationId: getFixturesResultsHeadToHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/player-results\n  method: get\n  operationId: getFixturesPlayerResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/player-results/last-x\n  method: get\n  operationId: getFixturesPlayerResultsLastX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixtures/results/queue/start\n  method: post\n  operationId: postFixturesResultsQueueStart\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fixtures/results/queue/stop\n  method: post\n  operationId: postFixturesResultsQueueStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /fixtures/results/queue/status\n  method: get\n  operationId: getFixturesResultsQueueStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /futures\n  method: get\n  operationId: getFutures\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /futures/odds\n  method: get\n  operationId: getFuturesOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grader/futures\n  method: get\n  operationId: getGraderFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grader/odds\n  method: get\n  operationId: getGraderOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parlay/odds\n  method: post\n  operationId: postParlayOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /injuries\n  method: get\n  operationId:\
  \ getInjuries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /injuries/predictions\n  method: get\n  operationId: getInjuriesPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues\n  method: get\n  operationId: getLeagues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leagues/active\n  method: get\n  operationId: getLeaguesActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: get\n  operationId: getMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /markets/active\n  method: get\n  operationId: getMarketsActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/settleable\n  method: get\n  operationId: getMarketsSettleable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market-types\n  method: get\n  operationId: getMarketTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players\n  method: get\n  operationId: getPlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sports\n  method: get\n  operationId: getSports\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sports/active\n  method: get\n  operationId: getSportsActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sportsbooks\n  method: get\n  operationId: getSportsbooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sportsbooks/active\n  method: get\n  operationId: getSportsbooksActive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sportsbooks/last-polled\n  method: get\n  operationId: getSportsbooksLastPolled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/odds/{sport}\n\
  \  method: get\n  operationId: getStreamOddsBySport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/results/{sport}\n  method: get\n  operationId: getStreamResultsBySport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/copilot/{sport}/odds\n  method: get\n  operationId: getStreamCopilotBySportOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conferences\n  method: get\n  operationId: getConferences\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /divisions\n  method: get\n  operationId: getDivisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments\n  method: get\n  operationId: getTournaments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tournaments/results\n  method: get\n  operationId: getTournamentsResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oddsjam/agentic-access/oddsjam-agentic-access.yml
summary_line: 38 operations · 2 acting · 1 human-in-the-loop
tags:
- Odds
- Sports Betting
- Sportsbook
- Real-Time
- Sports
---
