---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: autumn-labs-metrics-api-openapi.yml
  format: yaml
  label: Autumn Labs Metrics API
  slug: autumn-labs-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-metrics-api-openapi.yml
- filename: autumn-labs-sites-api-openapi.yml
  format: yaml
  label: Autumn Labs Sites API
  slug: autumn-labs-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-sites-api-openapi.yml
- filename: autumn-labs-station-api-openapi.yml
  format: yaml
  label: Autumn Labs Station API
  slug: autumn-labs-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-station-api-openapi.yml
- filename: autumn-labs-units-api-openapi.yml
  format: yaml
  label: Autumn Labs Units API
  slug: autumn-labs-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-labs/openapi/autumn-labs-units-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Autumn Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Autumn Labs exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Autumn Labs
provider_slug: autumn-labs
slug: autumn-labs-agentic-access
source_filename: autumn-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/autumn-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /metrics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /units\n  method: get\n  operationId: getUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /station/summary\n  method: get\n  operationId: getStationSummary\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites\n  method: get\n  operationId: getSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/autumn-labs/agentic-access/autumn-labs-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Manufacturing
- Industrial IoT
- Factory Analytics
- Statistical Process Control
- Manufacturing Execution
- Robotics
- Artificial Intelligence
---
