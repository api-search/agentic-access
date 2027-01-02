---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: cuelark-com-aircraft-api-openapi.yml
  format: yaml
  label: Cuelark Data Aircraft API
  slug: cuelark-com-aircraft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-aircraft-api-openapi.yml
- filename: cuelark-com-airports-api-openapi.yml
  format: yaml
  label: Cuelark Data Airports API
  slug: cuelark-com-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-airports-api-openapi.yml
- filename: cuelark-com-countries-api-openapi.yml
  format: yaml
  label: Cuelark Data Countries API
  slug: cuelark-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-countries-api-openapi.yml
- filename: cuelark-com-earthquakes-api-openapi.yml
  format: yaml
  label: Cuelark Data Earthquakes API
  slug: cuelark-com-earthquakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-earthquakes-api-openapi.yml
- filename: cuelark-com-meta-api-openapi.yml
  format: yaml
  label: Cuelark Data Meta API
  slug: cuelark-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-meta-api-openapi.yml
- filename: cuelark-com-time-and-sun-api-openapi.yml
  format: yaml
  label: Cuelark Data Time and sun API
  slug: cuelark-com-time-and-sun-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-time-and-sun-api-openapi.yml
- filename: cuelark-com-zip-codes-api-openapi.yml
  format: yaml
  label: Cuelark Data ZIP codes API
  slug: cuelark-com-zip-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuelark-com/openapi/cuelark-com-zip-codes-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cuelark Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Cuelark Data exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cuelark Data
provider_slug: cuelark-com
slug: cuelark-com-agentic-access
source_filename: cuelark-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/cuelark-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earthquakes\n  method: get\n  operationId: searchEarthquakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earthquakes/{id}\n  method: get\n  operationId: getEarthquake\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/airports\n  method: get\n  operationId: searchAirports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/airports/nearest\n  method: get\n  operationId: nearestAirports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/airports/{code}\n  method: get\n  operationId: getAirport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/distance\n  method: get\n  operationId: flightDistance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/cities\n  method: get\n  operationId: searchCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cities/{slug}\n  method: get\n  operationId: getCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time\n  method: get\n  operationId: getTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sun\n  method: get\n  operationId: getSun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{code}\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aircraft\n  method: get\n  operationId: lookupAircraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/aircraft/{n_number}\n  method: get\n  operationId: getAircraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zip\n  method: get\n  operationId: searchZips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zip/nearest\n  method: get\n  operationId: nearestZips\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zip/{zip}\n  method: get\n  operationId: getZip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cuelark-com/agentic-access/cuelark-com-agentic-access.yml
summary_line: 18 operations
tags:
- Company
- AI
- Data
- Tools
- OpenSource
---
