---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: pixelgust-com-public-api-v1-api-openapi.yml
  format: yaml
  label: PixelGust Public API v1 API
  slug: pixelgust-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-public-api-v1-api-openapi.yml
- filename: pixelgust-com-soil-api-openapi.yml
  format: yaml
  label: PixelGust Soil API
  slug: pixelgust-com-soil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixelgust-com/openapi/pixelgust-com-soil-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PixelGust Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'PixelGust exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PixelGust
provider_slug: pixelgust-com
slug: pixelgust-com-agentic-access
source_filename: pixelgust-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pixelgust-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /weather\n  method: get\n  operationId: v1_weather_weather_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather/forecast\n  method: get\n  operationId: v1_weather_forecast_weather_forecast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /weather/historical\n  method: get\n  operationId: v1_weather_historical_weather_historical_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terrain\n  method: get\n  operationId: v1_terrain_terrain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hazards\n  method: get\n  operationId: v1_hazards_hazards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /environment\n  method: get\n  operationId: v1_environment_environment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /proximity\n  method: get\n  operationId: v1_proximity_proximity_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soil\n  method: get\n  operationId: v1_soil_soil_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polygon/stats\n  method: post\n  operationId: v1_polygon_stats_polygon_stats_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: v1_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: v1_usage_usage_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soilgrids/v2.0/properties/query\n  method: get\n  operationId: soilgridsPropertiesQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /k/{api_key}/soilgrids/v2.0/properties/query\n  method: get\n  operationId: soilgridsPropertiesQueryKeyed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soilgrids/v2.0/properties/layers\n  method: get\n  operationId: soilgridsPropertiesLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /soilgrids/v2.0/classification/query\n  method: get\n  operationId: soilgridsClassificationQuery\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pixelgust-com/agentic-access/pixelgust-com-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Weather
- Climate
- Environmental Data
- MCP
---
