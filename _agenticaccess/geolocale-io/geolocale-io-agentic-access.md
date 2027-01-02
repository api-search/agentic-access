---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: geolocale-io-cities-api-openapi.yml
  format: yaml
  label: GeoLocale Cities API
  slug: geolocale-io-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-cities-api-openapi.yml
- filename: geolocale-io-compare-api-openapi.yml
  format: yaml
  label: GeoLocale Compare API
  slug: geolocale-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-compare-api-openapi.yml
- filename: geolocale-io-neighborhood-api-openapi.yml
  format: yaml
  label: GeoLocale Neighborhood API
  slug: geolocale-io-neighborhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geolocale-io/openapi/geolocale-io-neighborhood-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GeoLocale Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'GeoLocale exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GeoLocale
provider_slug: geolocale-io
slug: geolocale-io-agentic-access
source_filename: geolocale-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/geolocale-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /cities\n  method: get\n  operationId: findCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareNeighborhoods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /neighborhood\n  method: get\n  operationId: neighborhoodFacts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geolocale-io/agentic-access/geolocale-io-agentic-access.yml
summary_line: 3 operations
tags:
- Company
- Neighborhoods
- Geospatial
- OpenStreetMap
- Real Estate
- Relocation
- Points of Interest
- MCP
---
