---
acting_count: 0
action_class_counts:
  connected: 19
api_specs:
- filename: elek-ro-companies-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Companies API
  slug: elek-ro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-companies-api-openapi.yml
- filename: elek-ro-comparison-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Comparison API
  slug: elek-ro-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-comparison-api-openapi.yml
- filename: elek-ro-county-pages-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) County Pages API
  slug: elek-ro-county-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-county-pages-api-openapi.yml
- filename: elek-ro-coverage-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Coverage API
  slug: elek-ro-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-coverage-api-openapi.yml
- filename: elek-ro-ev-rates-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Ev Rates API
  slug: elek-ro-ev-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-ev-rates-api-openapi.yml
- filename: elek-ro-guides-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Guides API
  slug: elek-ro-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-guides-api-openapi.yml
- filename: elek-ro-locations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Locations API
  slug: elek-ro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-locations-api-openapi.yml
- filename: elek-ro-prosumers-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Prosumers API
  slug: elek-ro-prosumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-prosumers-api-openapi.yml
- filename: elek-ro-prosumers-json-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Prosumers.json API
  slug: elek-ro-prosumers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-prosumers-json-api-openapi.yml
- filename: elek-ro-recommendations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Recommendations API
  slug: elek-ro-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-recommendations-api-openapi.yml
- filename: elek-ro-services-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Services API
  slug: elek-ro-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-services-api-openapi.yml
- filename: elek-ro-stations-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Stations API
  slug: elek-ro-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-stations-api-openapi.yml
- filename: elek-ro-stations-geojson-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Stations.geojson API
  slug: elek-ro-stations-geojson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-stations-geojson-api-openapi.yml
- filename: elek-ro-suppliers-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Suppliers API
  slug: elek-ro-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-suppliers-api-openapi.yml
- filename: elek-ro-tariffs-api-openapi.yml
  format: yaml
  label: Elek (LIMIT SRL) Tariffs API
  slug: elek-ro-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elek-ro/openapi/elek-ro-tariffs-api-openapi.yml
consequence_counts:
  read: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elek (LIMIT SRL) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Elek (LIMIT SRL) exposes 19 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elek (LIMIT SRL)
provider_slug: elek-ro
slug: elek-ro-agentic-access
source_filename: elek-ro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/elek-ro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 19\n  by_consequence:\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/county-pages\n  method: get\n  operationId: list_county_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prosumers\n  method: get\n  operationId: list_prosumers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prosumers.json\n  method: get\n  operationId:\
  \ get_prosumer_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prosumers/history\n  method: get\n  operationId: get_prosumer_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ev-rates\n  method: get\n  operationId: list_ev_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guides\n  method: get\n  operationId: list_guides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suppliers\n  method: get\n  operationId: search_suppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suppliers/{id}\n  method: get\n  operationId: get_supplier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tariffs\n  method: get\n  operationId: search_tariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: search_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recommendations\n  method: get\n  operationId: recommend_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comparison\n  method: get\n  operationId: compare_companies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{cui}\n  method: get\n  operationId: get_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: get\n  operationId: list_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/services\n  method: get\n  operationId: list_services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage\n  method: get\n  operationId: get_coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/stations\n  method: get\n  operationId: search_stations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}\n  method: get\n  operationId: get_station\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations.geojson\n  method: get\n  operationId: search_stations_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/elek-ro/agentic-access/elek-ro-agentic-access.yml
summary_line: 19 operations
tags:
- Company
- Energy
- Open Data
- Romania
- Electricity
- EV Charging
---
