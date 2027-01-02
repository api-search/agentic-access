---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: veabird-com-beach-api-openapi.yml
  format: yaml
  label: Veabird Beach API
  slug: veabird-com-beach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-beach-api-openapi.yml
- filename: veabird-com-host-api-openapi.yml
  format: yaml
  label: Veabird Host API
  slug: veabird-com-host-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-host-api-openapi.yml
- filename: veabird-com-ski-api-openapi.yml
  format: yaml
  label: Veabird Ski API
  slug: veabird-com-ski-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-ski-api-openapi.yml
- filename: veabird-com-trip-api-openapi.yml
  format: yaml
  label: Veabird Trip API
  slug: veabird-com-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-trip-api-openapi.yml
- filename: veabird-com-weather-api-openapi.yml
  format: yaml
  label: Veabird Weather API
  slug: veabird-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veabird-com/openapi/veabird-com-weather-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veabird Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Veabird exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veabird
provider_slug: veabird-com
slug: veabird-com-agentic-access
source_filename: veabird-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/veabird-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /ski/match\n  method: get\n  operationId: find_ski_resorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ski/conditions\n  method: get\n  operationId: ski_conditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ski/resorts\n  method: get\n  operationId: search_ski_resorts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/resorts\n  method: get\n  operationId: search_beach_resorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/conditions\n  method: get\n  operationId: beach_conditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/rank\n  method: get\n  operationId: rank_beaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/better-nearby\n  method: get\n  operationId: better_nearby_beaches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /beach/sargassum\n  method: get\n  operationId: sargassum_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/hurricanes\n  method: get\n  operationId: hurricane_threats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/advisory\n  method: get\n  operationId: travel_advisory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/tides\n  method: get\n  operationId: tides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/model-skill\n  method: get\n  operationId: sargassum_model_skill\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/forecast\n  method: get\n  operationId: point_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/outlook\n  method: get\n  operationId: long_range_outlook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/skill\n  method: get\n  operationId: forecast_skill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trip/plan\n  method: get\n  operationId: plan_trip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trip/lodging\n  method:\
  \ get\n  operationId: find_lodging\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trip/flights\n  method: get\n  operationId: find_flights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /host/demand\n  method: get\n  operationId: property_demand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beach/hurricane-season\n  method: get\n  operationId: hurricane_season\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veabird-com/agentic-access/veabird-com-agentic-access.yml
summary_line: 20 operations
tags:
- Snow
- Beach
- Resorts
- Weather Data
---
