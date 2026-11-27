---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 8
api_specs:
- filename: arrivy-entity-apis-api-openapi.yml
  format: yaml
  label: Arrivy Entity APIs API
  slug: arrivy-entity-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arrivy/openapi/arrivy-entity-apis-api-openapi.yml
- filename: arrivy-location-report-apis-api-openapi.yml
  format: yaml
  label: Arrivy Location Report APIs API
  slug: arrivy-location-report-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arrivy/openapi/arrivy-location-report-apis-api-openapi.yml
- filename: arrivy-task-apis-api-openapi.yml
  format: yaml
  label: Arrivy Task APIs API
  slug: arrivy-task-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arrivy/openapi/arrivy-task-apis-api-openapi.yml
- filename: arrivy-task-status-apis-api-openapi.yml
  format: yaml
  label: Arrivy Task Status APIs API
  slug: arrivy-task-status-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arrivy/openapi/arrivy-task-status-apis-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arrivy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /entities/report
operation_count: 18
overview: 'Arrivy exposes 18 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arrivy
provider_slug: arrivy
slug: arrivy-agentic-access
source_filename: arrivy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/EntityAPI.json, openapi/LocationReportAPI.json, openapi/TaskAPI.json, openapi/TaskStatusAPI.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 10\n    connected: 8\n  by_consequence:\n    write: 9\n    read: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /entities/new\n  method: post\n  operationId: create_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}\n \
  \ method: get\n  operationId: get_entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entity_id}\n  method: put\n  operationId: update_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}\n  method: delete\n  operationId: delete_entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities\n  method: get\n  operationId: get_all_entities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/report\n  method: post\n  operationId: send_location_reports\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /entities/{entity_id}/readings\n  method: get\n  operationId: get_entity_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: get\n  operationId: get_all_entities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/new\n  method:\
  \ post\n  operationId: create_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}\n  method: get\n  operationId: get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}\n  method: put\n  operationId: update_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}\n  method: delete\n  operationId: delete_task\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: get_all_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/status/new\n  method: post\n  operationId: create_task_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/status/{taskstatus_id}\n  method: get\n  operationId: get_task_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /tasks/{task_id}/status/{taskstatus_id}\n  method: put\n  operationId: update_task_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/status/{taskstatus_id}\n  method: delete\n  operationId: delete_task_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/status\n  method: get\n  operationId: get_all_task_statuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/arrivy/agentic-access/arrivy-agentic-access.yml
summary_line: 18 operations · 10 acting
tags:
- Company
- Field Service Management
- Operations Software
- Cloud Platform
- Integration
---
