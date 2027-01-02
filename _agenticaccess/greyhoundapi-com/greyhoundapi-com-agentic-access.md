---
acting_count: 0
action_class_counts:
  connected: 70
api_specs:
- filename: greyhoundapi-com-breeding-api-openapi.yml
  format: yaml
  label: Greyhound API Breeding API
  slug: greyhoundapi-com-breeding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-breeding-api-openapi.yml
- filename: greyhoundapi-com-dogs-api-openapi.yml
  format: yaml
  label: Greyhound API Dogs API
  slug: greyhoundapi-com-dogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-dogs-api-openapi.yml
- filename: greyhoundapi-com-meetings-api-openapi.yml
  format: yaml
  label: Greyhound API Meetings API
  slug: greyhoundapi-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-meetings-api-openapi.yml
- filename: greyhoundapi-com-owners-api-openapi.yml
  format: yaml
  label: Greyhound API Owners API
  slug: greyhoundapi-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-owners-api-openapi.yml
- filename: greyhoundapi-com-platform-reference-api-openapi.yml
  format: yaml
  label: Greyhound API Platform & reference API
  slug: greyhoundapi-com-platform-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-platform-reference-api-openapi.yml
- filename: greyhoundapi-com-race-commentary-api-openapi.yml
  format: yaml
  label: Greyhound API Race commentary API
  slug: greyhoundapi-com-race-commentary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-race-commentary-api-openapi.yml
- filename: greyhoundapi-com-racecards-api-openapi.yml
  format: yaml
  label: Greyhound API Racecards API
  slug: greyhoundapi-com-racecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-racecards-api-openapi.yml
- filename: greyhoundapi-com-races-api-openapi.yml
  format: yaml
  label: Greyhound API Races API
  slug: greyhoundapi-com-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-races-api-openapi.yml
- filename: greyhoundapi-com-results-api-openapi.yml
  format: yaml
  label: Greyhound API Results API
  slug: greyhoundapi-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-results-api-openapi.yml
- filename: greyhoundapi-com-tracks-api-openapi.yml
  format: yaml
  label: Greyhound API Tracks API
  slug: greyhoundapi-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-tracks-api-openapi.yml
- filename: greyhoundapi-com-trainers-api-openapi.yml
  format: yaml
  label: Greyhound API Trainers API
  slug: greyhoundapi-com-trainers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-trainers-api-openapi.yml
- filename: greyhoundapi-com-weather-api-openapi.yml
  format: yaml
  label: Greyhound API Weather API
  slug: greyhoundapi-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-weather-api-openapi.yml
consequence_counts:
  read: 70
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Greyhound API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 70
overview: 'Greyhound API exposes 70 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 70 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Greyhound API
provider_slug: greyhoundapi-com
slug: greyhoundapi-com-agentic-access
source_filename: greyhoundapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/greyhoundapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 70\n  by_consequence:\n    read: 70\n  human_in_the_loop_required: 0\noperations:\n- path: /racecards/today\n  method: get\n  operationId: racecards-today\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /racecards/upcoming\n  method: get\n  operationId: racecards-upcoming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races\n  method: get\n  operationId: list-races\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}\n  method: get\n  operationId: get-race\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/runners\n  method: get\n  operationId: race-runners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/changes\n  method: get\n  operationId: race-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/weather\n  method: get\n  operationId: race-weather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /races/{race_id}/comments\n  method: get\n  operationId: race-comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/writeup\n  method: get\n  operationId: race-writeup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /writeups/upcoming\n  method: get\n  operationId: writeups-upcoming\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /writeups/results\n  method: get\n  operationId: writeups-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comments/vocabulary\n  method: get\n  operationId: comments-vocabulary\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/result\n  method: get\n  operationId: race-result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/next-runs\n  method: get\n  operationId: race-next-runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/status\n  method: get\n  operationId: race-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/layoff\n  method: get\n  operationId: dog-layoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/trend\n  method: get\n  operationId: dog-trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/precedents\n  method: get\n  operationId: race-precedents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/field\n  method: get\n  operationId: race-field\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/analysis\n  method: get\n  operationId: race-analysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/pace\n  method: get\n  operationId: race-pace\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/conditions\n  method: get\n  operationId: race-conditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/form\n  method: get\n  operationId: race-form\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /races/{race_id}/market\n  method: get\n  operationId: race-market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: get\n  operationId: markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /races/{race_id}/market/history\n  method: get\n  operationId: race-market-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/today\n  method: get\n  operationId: results-today\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/yesterday\n  method: get\n  operationId: results-yesterday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results\n  method: get\n  operationId: search-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/breakdown\n  method: get\n  operationId: results-breakdown\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/latest\n  method: get\n  operationId: latest-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings\n  method: get\n  operationId: list-meetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings/today\n  method: get\n  operationId: meetings-today\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings/calendar\n  method: get\n  operationId: meetings-calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /meetings/{meeting_id}/analysis\n  method: get\n  operationId: meeting-analysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings/{meeting_id}\n  method: get\n  operationId: get-meeting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/search\n  method: get\n  operationId: search-dogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}\n  method: get\n  operationId: get-dog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/form\n  method: get\n  operationId: dog-form\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/trials\n  method: get\n  operationId: dog-trials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/entries\n  method: get\n  operationId: dog-entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/prices\n  method: get\n  operationId: dog-prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/head-to-head/{rival_id}\n  method: get\n  operationId: dog-head-to-head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/pace\n\
  \  method: get\n  operationId: dog-pace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dogs/{dog_id}/stats\n  method: get\n  operationId: dog-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainers/search\n  method: get\n  operationId: search-trainers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainers/{trainer_id}\n  method: get\n  operationId: get-trainer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainers/{trainer_id}/runners\n  method: get\n  operationId: trainer-runners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainers/{trainer_id}/results\n  method: get\n  operationId: trainer-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trainers/{trainer_id}/stats\n  method: get\n  operationId: trainer-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/search\n  method: get\n  operationId: search-owners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/{owner_id}\n  method: get\n  operationId: get-owner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/{owner_id}/stats\n\
  \  method: get\n  operationId: owner-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks\n  method: get\n  operationId: list-tracks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}\n  method: get\n  operationId: get-track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/races\n  method: get\n  operationId: track-races\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/stats\n  method: get\n  operationId: track-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/trap-history\n  method: get\n  operationId: track-trap-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracks/{track_id}/weather-effect\n  method: get\n  operationId: track-weather-effect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sires\n  method: get\n  operationId: list-sires\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sires/{sire_id}/stats\n  method: get\n  operationId: sire-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sires/{sire_id}/progeny\n  method: get\n\
  \  operationId: sire-progeny\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dams\n  method: get\n  operationId: list-dams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dams/{dam_id}/stats\n  method: get\n  operationId: dam-stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dams/{dam_id}/progeny\n  method: get\n  operationId: dam-progeny\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: api-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /coverage\n  method: get\n  operationId: coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive\n  method: get\n  operationId: archive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference\n  method: get\n  operationId: reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/greyhoundapi-com/agentic-access/greyhoundapi-com-agentic-access.yml
summary_line: 70 operations
tags:
- Company
- Racing
- SportsData
- API
- Greyhound
---
