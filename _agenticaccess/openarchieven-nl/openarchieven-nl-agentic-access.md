---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: openarchieven-nl-records-api-openapi.yml
  format: yaml
  label: Open Archives Records API
  slug: openarchieven-nl-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openarchieven-nl/openapi/openarchieven-nl-records-api-openapi.yml
- filename: openarchieven-nl-related-api-openapi.yml
  format: yaml
  label: Open Archives Related API
  slug: openarchieven-nl-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openarchieven-nl/openapi/openarchieven-nl-related-api-openapi.yml
- filename: openarchieven-nl-stats-api-openapi.yml
  format: yaml
  label: Open Archives Stats API
  slug: openarchieven-nl-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openarchieven-nl/openapi/openarchieven-nl-stats-api-openapi.yml
- filename: openarchieven-nl-transcriptions-api-openapi.yml
  format: yaml
  label: Open Archives Transcriptions API
  slug: openarchieven-nl-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openarchieven-nl/openapi/openarchieven-nl-transcriptions-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Archives Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Open Archives exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Archives
provider_slug: openarchieven-nl
slug: openarchieven-nl-agentic-access
source_filename: openarchieven-nl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openarchieven-nl-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /records/search.json\n  method: get\n  operationId: searchRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/show.json\n  method: get\n  operationId: showRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/match.json\n  method: get\n  operationId:\
  \ matchRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/yearsago.json\n  method: get\n  operationId: getBirthsYearsAgo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/getBirths.json\n  method: get\n  operationId: getBirths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/getDeaths.json\n  method: get\n  operationId: getDeaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/getMarriages.json\n  method: get\n  operationId: getMarriages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/archives.json\n  method: get\n  operationId: getArchives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/records.json\n  method: get\n  operationId: getRecordStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/sources.json\n  method: get\n  operationId: getSourceTypeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/events.json\n  method: get\n  operationId: getEventTypeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/comments.json\n  method: get\n  operationId: getCommentStats\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/familynames.json\n  method: get\n  operationId: getFamilyNameStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/firstnames.json\n  method: get\n  operationId: getFirstNameStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/professions.json\n  method: get\n  operationId: getProfessionStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/breakdown.json\n  method: get\n  operationId: getBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /related/weather.json\n  method: get\n  operationId: getHistoricalWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /related/census.json\n  method: get\n  operationId: getCensusData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions/search.json\n  method: get\n  operationId: searchTranscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions/browse.json\n  method: get\n  operationId: browseTranscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions/show.json\n\
  \  method: get\n  operationId: showTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openarchieven-nl/agentic-access/openarchieven-nl-agentic-access.yml
summary_line: 21 operations
tags:
- Genealogy
- Archives
- Dutch
- Open Data
- Search
---
