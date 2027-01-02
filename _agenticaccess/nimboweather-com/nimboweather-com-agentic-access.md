---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: nimboweather-com-api-key-usage-api-openapi.yml
  format: yaml
  label: Nimbo Weather API key usage API
  slug: nimboweather-com-api-key-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-api-key-usage-api-openapi.yml
- filename: nimboweather-com-map-palettes-api-openapi.yml
  format: yaml
  label: Nimbo Weather Map palettes API
  slug: nimboweather-com-map-palettes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-map-palettes-api-openapi.yml
- filename: nimboweather-com-rain-nowcast-api-openapi.yml
  format: yaml
  label: Nimbo Weather Rain nowcast API
  slug: nimboweather-com-rain-nowcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-rain-nowcast-api-openapi.yml
- filename: nimboweather-com-rain-radar-map-tiles-api-openapi.yml
  format: yaml
  label: Nimbo Weather Rain radar map tiles API
  slug: nimboweather-com-rain-radar-map-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-rain-radar-map-tiles-api-openapi.yml
- filename: nimboweather-com-service-status-api-openapi.yml
  format: yaml
  label: Nimbo Weather Service status API
  slug: nimboweather-com-service-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-service-status-api-openapi.yml
- filename: nimboweather-com-frames-api-openapi.yml
  format: yaml
  label: Nimbo Weather Frames API
  slug: nimboweather-com-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-frames-api-openapi.yml
- filename: nimboweather-com-keys-api-openapi.yml
  format: yaml
  label: Nimbo Weather Keys API
  slug: nimboweather-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-keys-api-openapi.yml
- filename: nimboweather-com-nowcast-api-openapi.yml
  format: yaml
  label: Nimbo Weather Nowcast API
  slug: nimboweather-com-nowcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-nowcast-api-openapi.yml
- filename: nimboweather-com-status-api-openapi.yml
  format: yaml
  label: Nimbo Weather Status API
  slug: nimboweather-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-status-api-openapi.yml
- filename: nimboweather-com-tiles-api-openapi.yml
  format: yaml
  label: Nimbo Weather Tiles API
  slug: nimboweather-com-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nimboweather-com/openapi/nimboweather-com-tiles-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nimbo Weather Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Nimbo Weather exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nimbo Weather
provider_slug: nimboweather-com
slug: nimboweather-com-agentic-access
source_filename: nimboweather-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/nimboweather-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/status\n  method: get\n  operationId: status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nowcast\n  method: get\n  operationId: nowcast_v1_nowcast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/palettes\n  method: get\n  operationId: palettes_v1_palettes_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tiles/index\n  method: get\n  operationId: tiles_index_v1_tiles_index_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/{layer}/latest/{offset_min}/{z}/{x}/{y}.webp\n  method: get\n  operationId: latest_tile_tiles__layer__latest__offset_min___z___x___y__webp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/{layer}/{issue}/{valid}/{z}/{x}/{y}.webp\n  method: get\n  operationId: tile_tiles__layer___issue___valid___z___x___y__webp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/me\n  method:\
  \ get\n  operationId: me_v1_keys_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nimboweather-com/agentic-access/nimboweather-com-agentic-access.yml
summary_line: 7 operations
tags:
- Weather
- Rain
- Europe
- Forecast
- Rain Radar
- Precipitation
- Nowcast
---
