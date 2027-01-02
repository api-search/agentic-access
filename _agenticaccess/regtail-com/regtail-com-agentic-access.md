---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: regtail-com-account-api-openapi.yml
  format: yaml
  label: RegTail Account API
  slug: regtail-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-account-api-openapi.yml
- filename: regtail-com-checks-api-openapi.yml
  format: yaml
  label: RegTail Checks API
  slug: regtail-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-checks-api-openapi.yml
- filename: regtail-com-mot-index-api-openapi.yml
  format: yaml
  label: RegTail MOT Index API
  slug: regtail-com-mot-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-mot-index-api-openapi.yml
- filename: regtail-com-sandbox-api-openapi.yml
  format: yaml
  label: RegTail Sandbox API
  slug: regtail-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-sandbox-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RegTail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'RegTail exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RegTail
provider_slug: regtail-com
slug: regtail-com-agentic-access
source_filename: regtail-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/regtail-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/vehicles/{plate}\n  method: get\n  operationId: get_vehicle_api_v1_vehicles__plate__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vehicles/from-photo\n  method: post\n  operationId: post_photo_api_v1_vehicles_from_photo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/vehicles/{plate}/advice\n  method: get\n  operationId: get_advice_api_v1_vehicles__plate__advice_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credits\n  method: get\n  operationId: get_credits_api_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plates/{plate}\n  method: get\n  operationId: get_plate_api_v1_plates__plate__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox/scenarios\n  method: get\n  operationId: get_scenarios_api_v1_sandbox_scenarios_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sandbox/scenarios/{name}\n  method: get\n  operationId: get_scenario_api_v1_sandbox_scenarios__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mot-stats\n  method: get\n  operationId: get_mot_stats_api_v1_mot_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mot-stats/{node}\n  method: get\n  operationId: get_mot_stats_node_api_v1_mot_stats__node__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/regtail-com/agentic-access/regtail-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- MOT
- Used Car History
- Vehicle Checks
---
