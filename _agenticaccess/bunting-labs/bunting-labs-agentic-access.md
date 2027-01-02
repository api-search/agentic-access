---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 1
api_specs:
- filename: bunting-labs-layers-api-openapi.yml
  format: yaml
  label: Bunting Labs Layers API
  slug: bunting-labs-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunting-labs/openapi/bunting-labs-layers-api-openapi.yml
- filename: bunting-labs-maps-api-openapi.yml
  format: yaml
  label: Bunting Labs Maps API
  slug: bunting-labs-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunting-labs/openapi/bunting-labs-maps-api-openapi.yml
consequence_counts:
  read: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bunting Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Bunting Labs exposes 7 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bunting Labs
provider_slug: bunting-labs
slug: bunting-labs-agentic-access
source_filename: bunting-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/bunting-labs-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 6\n    connected: 1\n  by_consequence:\n    write: 6\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/maps/create\n  method: post\n  operationId: create_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maps/{original_map_id}/layers\n  method: post\n  operationId: upload_layer_to_map\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maps/{map_id}/render.png\n  method: get\n  operationId: render_map_to_png\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maps/{map_id}\n  method: patch\n  operationId: update_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/layers/{layer_id}/style\n  method: post\n  operationId: set_layer_style\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/layer/{layer_id}\n  method: patch\n  operationId: update_layer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project_id}\n  method: delete\n  operationId: delete_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bunting-labs/agentic-access/bunting-labs-agentic-access.yml
summary_line: 7 operations · 6 acting
tags:
- Company
- Biotechnology
- Laboratory Automation
- Artificial Intelligence
- Cloud APIs
---
