---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 18
api_specs:
- filename: weenat-authentication-api-openapi.yml
  format: yaml
  label: Weenat Authentication API
  slug: weenat-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-authentication-api-openapi.yml
- filename: weenat-data-api-openapi.yml
  format: yaml
  label: Weenat Data API
  slug: weenat-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-data-api-openapi.yml
- filename: weenat-device-api-openapi.yml
  format: yaml
  label: Weenat Device API
  slug: weenat-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-device-api-openapi.yml
- filename: weenat-farm-api-openapi.yml
  format: yaml
  label: Weenat Farm API
  slug: weenat-farm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-farm-api-openapi.yml
- filename: weenat-metadata-api-openapi.yml
  format: yaml
  label: Weenat Metadata API
  slug: weenat-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-metadata-api-openapi.yml
- filename: weenat-network-api-openapi.yml
  format: yaml
  label: Weenat Network API
  slug: weenat-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-network-api-openapi.yml
- filename: weenat-plot-api-openapi.yml
  format: yaml
  label: Weenat Plot API
  slug: weenat-plot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-plot-api-openapi.yml
- filename: weenat-weather-data-api-openapi.yml
  format: yaml
  label: Weenat Weather Data API
  slug: weenat-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-weather-data-api-openapi.yml
consequence_counts:
  read: 18
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Weenat Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Weenat exposes 20 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Weenat
provider_slug: weenat
slug: weenat-agentic-access
source_filename: weenat-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/weenat-openapi.yml, openapi/weenat-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 18\n    acting: 2\n  by_consequence:\n    read: 18\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/data/devices/{id}/\n  method: get\n  operationId: Retrieve historical weather data of a device\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data/plots/{id}/\n  method: get\n  operationId: Retrieve historical weather data on a plot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data/plots/{id}/irrigation_planning/\n  method: get\n  operationId: Retrieve the irrigation planning of a plot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/devices/\n  method: get\n  operationId: List all devices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/devices/{id}/\n  method: get\n  operationId: Retrieve a device\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/affiliates/\n  method: get\n  operationId: List all affiliates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v3/organizations/affiliates/{id}/\n  method: get\n  operationId: Retrieve an affiliate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/farms/\n  method: get\n  operationId: List all farms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/farms/{id}/\n  method: get\n  operationId: Retrieve a farm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/networks/\n  method: get\n  operationId: List all networks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/organizations/networks/{id}/\n  method: get\n \
  \ operationId: Retrieve a network\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/plots/\n  method: get\n  operationId: List all plots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/plots/{id}/\n  method: get\n  operationId: Retrieve a plot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/plots/irrigation_planning/\n  method: get\n  operationId: List the plots with irrigation planning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-token-auth/\n  method: post\n  operationId: devs_api_token_obtain\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-token-refresh/\n  method: post\n  operationId: devs_api_token_refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/access/plots/\n  method: get\n  operationId: devs_api_list_plots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/access/plots/{plot_id}/last/\n  method: get\n  operationId: devs_api_get_last_measures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/access/plots/{plot_id}/measures/\n  method: get\n  operationId: devs_api_get_measures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/access/plots/{plot_id}/measures_etp/\n  method: get\n  operationId: devs_api_get_measures_etp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/weenat/agentic-access/weenat-agentic-access.yml
summary_line: 20 operations · 2 acting
tags:
- Company
- Agriculture
- AgTech
- Weather
- Irrigation
- IoT
- Sensors
- Soil Moisture
---
