---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: microsoft-azure-maps-search-api-openapi.yml
  format: yaml
  label: Azure Maps Search API
  slug: microsoft-azure-maps-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-search-api-openapi.yml
- filename: microsoft-azure-maps-geocode-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode API
  slug: microsoft-azure-maps-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-api-openapi.yml
- filename: microsoft-azure-maps-geocode-autocomplete-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode:autocomplete API
  slug: microsoft-azure-maps-geocode-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-autocomplete-api-openapi.yml
- filename: microsoft-azure-maps-geocode-batch-api-openapi.yml
  format: yaml
  label: Azure Maps Geocode:batch API
  slug: microsoft-azure-maps-geocode-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geocode-batch-api-openapi.yml
- filename: microsoft-azure-maps-geolocation-api-openapi.yml
  format: yaml
  label: Azure Maps Geolocation API
  slug: microsoft-azure-maps-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-geolocation-api-openapi.yml
- filename: microsoft-azure-maps-map-api-openapi.yml
  format: yaml
  label: Azure Maps Map API
  slug: microsoft-azure-maps-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-map-api-openapi.yml
- filename: microsoft-azure-maps-reversegeocode-api-openapi.yml
  format: yaml
  label: Azure Maps Reverse Geocode API
  slug: microsoft-azure-maps-reversegeocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-reversegeocode-api-openapi.yml
- filename: microsoft-azure-maps-reversegeocode-batch-api-openapi.yml
  format: yaml
  label: Azure Maps Reverse Geocode:batch API
  slug: microsoft-azure-maps-reversegeocode-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-reversegeocode-batch-api-openapi.yml
- filename: microsoft-azure-maps-route-api-openapi.yml
  format: yaml
  label: Azure Maps Route API
  slug: microsoft-azure-maps-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-route-api-openapi.yml
- filename: microsoft-azure-maps-timezone-api-openapi.yml
  format: yaml
  label: Azure Maps Timezone API
  slug: microsoft-azure-maps-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-timezone-api-openapi.yml
- filename: microsoft-azure-maps-traffic-api-openapi.yml
  format: yaml
  label: Azure Maps Traffic API
  slug: microsoft-azure-maps-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-traffic-api-openapi.yml
- filename: microsoft-azure-maps-weather-api-openapi.yml
  format: yaml
  label: Azure Maps Weather API
  slug: microsoft-azure-maps-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-weather-api-openapi.yml
- filename: microsoft-azure-maps-accounts-api-openapi.yml
  format: yaml
  label: Azure Maps Accounts API
  slug: microsoft-azure-maps-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-accounts-api-openapi.yml
- filename: microsoft-azure-maps-creators-api-openapi.yml
  format: yaml
  label: Azure Maps Creators API
  slug: microsoft-azure-maps-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-creators-api-openapi.yml
- filename: microsoft-azure-maps-operations-api-openapi.yml
  format: yaml
  label: Azure Maps Operations API
  slug: microsoft-azure-maps-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-maps/openapi/microsoft-azure-maps-operations-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Maps Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Azure Maps exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Maps
provider_slug: microsoft-azure-maps
slug: microsoft-azure-maps-agentic-access
source_filename: microsoft-azure-maps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-azure-maps-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /search/address/{format}\n  method: get\n  operationId: searchAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /search/address/reverse/{format}\n  method: get\n  operationId: reverseGeocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - user_impersonation\n- path: /search/poi/{format}\n  method: get\n  operationId: searchPoi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n- path: /search/fuzzy/{format}\n  method: get\n  operationId: fuzzySearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - user_impersonation\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-maps/agentic-access/microsoft-azure-maps-agentic-access.yml
summary_line: 4 operations
tags:
- Geocoding
- Geospatial
- Location
- Maps
- Mobility
- Routing
- Traffic
- Weather
---
