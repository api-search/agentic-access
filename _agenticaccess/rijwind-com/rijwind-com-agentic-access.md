---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: rijwind-com-geocoding-api-openapi.yml
  format: yaml
  label: Rijwind Geocoding API
  slug: rijwind-com-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-geocoding-api-openapi.yml
- filename: rijwind-com-routing-api-openapi.yml
  format: yaml
  label: Rijwind Routing API
  slug: rijwind-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-routing-api-openapi.yml
- filename: rijwind-com-static-maps-api-openapi.yml
  format: yaml
  label: Rijwind Static Maps API
  slug: rijwind-com-static-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-static-maps-api-openapi.yml
- filename: rijwind-com-tiles-api-openapi.yml
  format: yaml
  label: Rijwind Tiles API
  slug: rijwind-com-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rijwind-com/openapi/rijwind-com-tiles-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rijwind Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /optimized-route/v1
operation_count: 12
overview: 'Rijwind exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rijwind
provider_slug: rijwind-com
slug: rijwind-com-agentic-access
source_filename: rijwind-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rijwind-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 6\n    connected: 6\n  by_consequence:\n    write: 5\n    physical: 1\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /directions-matrix/v1\n  method: post\n  operationId: matrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directions/v1\n  method: post\n  operationId: route\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /elevation/v1\n  method: post\n  operationId: elevation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /isochrone/v1\n  method: post\n  operationId: isochrone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /map-matching/v1\n  method: post\n  operationId: map_matching\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /optimized-route/v1\n  method: post\n  operationId: optimized_route\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/geocode/v1/autocomplete\n  method: get\n  operationId: geocode_autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/geocode/v1/forward\n  method: get\n  operationId: geocode_search\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/geocode/v1/reverse\n  method: get\n  operationId: geocode_reverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styles/v1/{style}/static/{position}/{size}\n  method: get\n  operationId: static_map\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/v1/terrain/{z}/{x}/{y}\n  method: get\n  operationId: get_terrain_tile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiles/v1/token\n  method: get\n  operationId: sign_tile_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rijwind-com/agentic-access/rijwind-com-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Mapping
- Geocoding
- Routing
- Location Data
---
