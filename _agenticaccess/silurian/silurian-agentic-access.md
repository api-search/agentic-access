---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: silurian-cyclones-api-openapi.yml
  format: yaml
  label: Silurian AI Cyclones API
  slug: silurian-cyclones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-cyclones-api-openapi.yml
- filename: silurian-forecast-api-openapi.yml
  format: yaml
  label: Silurian AI Forecast API
  slug: silurian-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-forecast-api-openapi.yml
- filename: silurian-health-api-openapi.yml
  format: yaml
  label: Silurian AI Health API
  slug: silurian-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-health-api-openapi.yml
- filename: silurian-past-api-openapi.yml
  format: yaml
  label: Silurian AI Past API
  slug: silurian-past-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-past-api-openapi.yml
- filename: silurian-portfolios-api-openapi.yml
  format: yaml
  label: Silurian AI Portfolios API
  slug: silurian-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-portfolios-api-openapi.yml
- filename: silurian-silurian-api-api-openapi.yml
  format: yaml
  label: Silurian AI Silurian API² API
  slug: silurian-silurian-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/silurian/openapi/silurian-silurian-api-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Silurian AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Silurian AI exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Silurian AI
provider_slug: silurian
slug: silurian-agentic-access
source_filename: silurian-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/silurian-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecast/daily\n  method: get\n  operationId: get_daily_forecast\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecast/hourly\n  method: get\n  operationId: get_hourly_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolio_id}/features\n  method: get\n  operationId: get_portfolio_features\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolio_id}/forecasts\n  method: get\n  operationId: get_portfolio_forecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolio_id}/observations\n  method: get\n  operationId: get_portfolio_observations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolio_id}/observations/vmetrics\n  method: post\n  operationId: post_observation_vmetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolios/{portfolio_id}/init_time\n  method: get\n  operationId: get_portfolio_init_time\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolios/{portfolio_id}/scorecard\n  method: get\n  operationId: get_portfolio_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /past/forecast/daily\n  method: get\n  operationId: get_past_daily_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /past/forecast/hourly\n  method: get\n  operationId: get_past_hourly_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyclones/forecasts\n  method: get\n  operationId: get_cyclone_forecasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyclones/forecasts/{storm_id}/track\n  method: get\n  operationId: get_cyclone_forecast_track\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyclones/forecasts/{storm_id}/cone\n  method: get\n  operationId:\
  \ get_cyclone_forecast_cone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/silurian/agentic-access/silurian-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Company
- Weather
- Forecasting
- Artificial Intelligence
- Foundation Models
- Climate
- Energy
- Tropical Cyclones
---
