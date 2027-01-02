---
acting_count: 0
action_class_counts:
  connected: 28
api_specs:
- filename: racecalendar-app-app-api-openapi.yml
  format: yaml
  label: Race Calendar App API
  slug: racecalendar-app-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-app-api-openapi.yml
- filename: racecalendar-app-editorial-api-openapi.yml
  format: yaml
  label: Race Calendar Editorial API
  slug: racecalendar-app-editorial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-editorial-api-openapi.yml
- filename: racecalendar-app-history-api-openapi.yml
  format: yaml
  label: Race Calendar History API
  slug: racecalendar-app-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-history-api-openapi.yml
- filename: racecalendar-app-mcp-api-openapi.yml
  format: yaml
  label: Race Calendar MCP API
  slug: racecalendar-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-mcp-api-openapi.yml
- filename: racecalendar-app-seasons-api-openapi.yml
  format: yaml
  label: Race Calendar Seasons API
  slug: racecalendar-app-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-seasons-api-openapi.yml
- filename: racecalendar-app-seo-index-api-openapi.yml
  format: yaml
  label: Race Calendar Seo Index API
  slug: racecalendar-app-seo-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/racecalendar-app/openapi/racecalendar-app-seo-index-api-openapi.yml
consequence_counts:
  read: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Race Calendar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Race Calendar exposes 28 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Race Calendar
provider_slug: racecalendar-app
slug: racecalendar-app-agentic-access
source_filename: racecalendar-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/racecalendar-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 28\n  by_consequence:\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/mcp/history/search\n  method: get\n  operationId: searchF1History\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/mcp/updates\n  method: get\n  operationId: listF1Updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/mcp/comparisons\n  method:\
  \ get\n  operationId: compareF1Competitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/app/ios-version-policy\n  method: get\n  operationId: getIosVersionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/editorial/updates/latest\n  method: get\n  operationId: listEditorialUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/seasons\n  method: get\n  operationId: listHistoricalSeasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/web-data\n  method: get\n  operationId: getHistoricalWebData\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/seasons/{year}\n  method: get\n  operationId: getHistoricalSeason\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/seasons/{year}/races/{round}/results\n  method: get\n  operationId: getHistoricalRaceResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons\n  method: get\n  operationId: listSeasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/snapshot\n  method: get\n  operationId: getSeasonSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/schedule\n  method: get\n  operationId: getSeasonSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/standings\n  method: get\n  operationId: getSeasonStandings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends\n  method: get\n  operationId: listRaceWeekends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}\n  method: get\n  operationId: getRaceWeekend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/preview\n  method: get\n  operationId: getRaceWeekendPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/track\n  method: get\n  operationId: getRaceWeekendTrack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}\n  method: get\n  operationId: getRaceWeekendSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/results\n  method: get\n  operationId: getRaceWeekendSessionResults\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/starting-grid\n  method: get\n  operationId: getRaceWeekendStartingGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/session-summary\n  method: get\n  operationId: getSessionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/strategy-summary\n  method: get\n  operationId: getStrategySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/weather-summary\n  method: get\n  operationId: getWeatherSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/timeline-summary\n  method: get\n  operationId: getTimelineSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/championship-summary\n  method: get\n  operationId: getChampionshipSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/race-weekends/{meetingKey}/sessions/{sessionKey}/drivers/{driverNumber}/summary\n\
  \  method: get\n  operationId: getDriverSessionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seasons/{year}/tracks\n  method: get\n  operationId: listSeasonTracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/seo-index\n  method: get\n  operationId: getSeoIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/racecalendar-app/agentic-access/racecalendar-app-agentic-access.yml
summary_line: 28 operations
tags:
- Company
- F1
- Schedule
- Mobile
---
