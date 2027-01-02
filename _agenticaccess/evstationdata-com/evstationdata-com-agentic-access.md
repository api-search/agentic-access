---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: evstationdata-com-changes-api-openapi.yml
  format: yaml
  label: EVStationData Changes API
  slug: evstationdata-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-changes-api-openapi.yml
- filename: evstationdata-com-coverage-api-openapi.yml
  format: yaml
  label: EVStationData Coverage API
  slug: evstationdata-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-coverage-api-openapi.yml
- filename: evstationdata-com-export-api-openapi.yml
  format: yaml
  label: EVStationData Export API
  slug: evstationdata-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-export-api-openapi.yml
- filename: evstationdata-com-stations-api-openapi.yml
  format: yaml
  label: EVStationData Stations API
  slug: evstationdata-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-stations-api-openapi.yml
- filename: evstationdata-com-status-api-openapi.yml
  format: yaml
  label: EVStationData Status API
  slug: evstationdata-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-status-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EVStationData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'EVStationData exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EVStationData
provider_slug: evstationdata-com
slug: evstationdata-com-agentic-access
source_filename: evstationdata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/evstationdata-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/stations\n  method: get\n  operationId: findStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stations/{id}\n  method: get\n  operationId: getStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export\n  method: get\n  operationId: exportStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/evstationdata-com/agentic-access/evstationdata-com-agentic-access.yml
summary_line: 6 operations
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Mobility
- Transportation
- Geolocation
- Mapping
---
