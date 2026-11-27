---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: meteosource-air-quality-data-api-locations-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Locations API
  slug: meteosource-air-quality-data-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-locations-api-openapi.yml
- filename: meteosource-air-quality-data-api-weather-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Weather API
  slug: meteosource-air-quality-data-api-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-weather-api-openapi.yml
- filename: meteosource-air-quality-data-api-weather-maps-api-openapi.yml
  format: yaml
  label: MeteoSource Air Quality Data API Weather maps API
  slug: meteosource-air-quality-data-api-weather-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteosource-air-quality-data-api/openapi/meteosource-air-quality-data-api-weather-maps-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MeteoSource Air Quality Data API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'MeteoSource Air Quality Data API exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MeteoSource Air Quality Data API
provider_slug: meteosource-air-quality-data-api
slug: meteosource-air-quality-data-api-agentic-access
source_filename: meteosource-air-quality-data-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/meteosource-air-quality-data-api-locations-api-openapi.yml, openapi/meteosource-air-quality-data-api-weather-api-openapi.yml,\n  openapi/meteosource-air-quality-data-api-weather-maps-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /find_places\n  method: get\n  operationId: find_places_find_places_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /find_places_prefix\n  method: get\n  operationId: find_places_prefix_find_places_prefix_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nearest_place\n  method: get\n  operationId: nearest_place_nearest_place_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point\n  method: get\n  operationId: point_point_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /air_quality\n  method: get\n  operationId: air_quality_air_quality_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time_machine\n  method: get\n  operationId: time_machine_time_machine_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: get\n  operationId: map_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/meteosource-air-quality-data-api/agentic-access/meteosource-air-quality-data-api-agentic-access.yml
summary_line: 7 operations
tags:
- Air Quality
- Environmental Data
- Forecasting
- Weather
---
