---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: permitscouter-com-contractors-api-openapi.yml
  format: yaml
  label: Permit Scouter Contractors API
  slug: permitscouter-com-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-contractors-api-openapi.yml
- filename: permitscouter-com-coverage-api-openapi.yml
  format: yaml
  label: Permit Scouter Coverage API
  slug: permitscouter-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-coverage-api-openapi.yml
- filename: permitscouter-com-health-api-openapi.yml
  format: yaml
  label: Permit Scouter Health API
  slug: permitscouter-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-health-api-openapi.yml
- filename: permitscouter-com-permit-scouter-api-openapi.yml
  format: yaml
  label: Permit Scouter Permit Scouter API
  slug: permitscouter-com-permit-scouter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-permit-scouter-api-openapi.yml
- filename: permitscouter-com-permits-api-openapi.yml
  format: yaml
  label: Permit Scouter Permits API
  slug: permitscouter-com-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-permits-api-openapi.yml
- filename: permitscouter-com-properties-api-openapi.yml
  format: yaml
  label: Permit Scouter Properties API
  slug: permitscouter-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-properties-api-openapi.yml
- filename: permitscouter-com-sample-api-openapi.yml
  format: yaml
  label: Permit Scouter Sample API
  slug: permitscouter-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permitscouter-com/openapi/permitscouter-com-sample-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Permit Scouter Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Permit Scouter exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Permit Scouter
provider_slug: permitscouter-com
slug: permitscouter-com-agentic-access
source_filename: permitscouter-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/permitscouter-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId: coverage_coverage_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sample\n  method: get\n  operationId: sample_sample_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permits/search\n  method: get\n  operationId: search_permits_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permits/{source}/{permit_number}\n  method: get\n  operationId: permit_detail_permits__source___permit_number__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /properties/history\n  method: get\n  operationId: property_history_properties_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contractors/{contractor_key}/history\n  method: get\n  operationId: contractor_history_contractors__contractor_key__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/permitscouter-com/agentic-access/permitscouter-com-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Real-Time Data
- Building Permits
- USDC Payments
---
