---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: carvector-io-dtc-api-openapi.yml
  format: yaml
  label: CarVector.io DTC API
  slug: carvector-io-dtc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-dtc-api-openapi.yml
- filename: carvector-io-meta-api-openapi.yml
  format: yaml
  label: CarVector.io Meta API
  slug: carvector-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-meta-api-openapi.yml
- filename: carvector-io-safety-api-openapi.yml
  format: yaml
  label: CarVector.io Safety API
  slug: carvector-io-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-safety-api-openapi.yml
- filename: carvector-io-vehicles-api-openapi.yml
  format: yaml
  label: CarVector.io Vehicles API
  slug: carvector-io-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carvector-io/openapi/carvector-io-vehicles-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CarVector.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'CarVector.io exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CarVector.io
provider_slug: carvector-io
slug: carvector-io-agentic-access
source_filename: carvector-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/carvector-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/vehicles\n  method: get\n  operationId: searchVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/{id}\n  method: get\n  operationId: getVehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/{id}/recalls\n  method: get\n  operationId: getVehicleRecalls\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/{id}/complaints\n  method: get\n  operationId: getVehicleComplaints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/{id}/tsbs\n  method: get\n  operationId: getVehicleTsbs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vehicles/{id}/investigations\n  method: get\n  operationId: getVehicleInvestigations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dtc/{code}\n  method: get\n  operationId: lookupDtc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/carvector-io/agentic-access/carvector-io-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Automotive
- Vehicle Data
- Vehicle Recalls
- Diagnostic Trouble Codes
- MCP
- Fleet Management
---
