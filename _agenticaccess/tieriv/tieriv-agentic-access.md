---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: tieriv-fms-map-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Map API
  slug: tieriv-fms-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-map-api-api-openapi.yml
- filename: tieriv-fms-project-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Project API
  slug: tieriv-fms-project-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-project-api-api-openapi.yml
- filename: tieriv-fms-schedule-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Schedule API
  slug: tieriv-fms-schedule-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-schedule-api-api-openapi.yml
- filename: tieriv-fms-vehicle-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Vehicle API
  slug: tieriv-fms-vehicle-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-vehicle-api-api-openapi.yml
- filename: tieriv-fms-websocket-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS WebSocket API
  slug: tieriv-fms-websocket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-websocket-api-api-openapi.yml
consequence_counts:
  read: 13
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TIER IV Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'TIER IV exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TIER IV
provider_slug: tieriv
slug: tieriv-agentic-access
source_filename: tieriv-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/tieriv-fms-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 13\n    acting: 6\n  by_consequence:\n    read: 13\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /projects/{project_id}/environments\n  method: get\n  operationId: getEnvironmentList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}\n  method: get\n  operationId: getEnvironment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/places\n  method: get\n  operationId: getPlaceList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/route_search\n  method: get\n  operationId: searchRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/routes/{route_id}\n  method: get\n  operationId: getRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/schedules\n  method: post\n  operationId: registerSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/environments/{environment_id}/schedules\n  method: get\n  operationId: getEnvironmentScheduleList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/schedules/{schedule_id}\n  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/schedules/{schedule_id}/cancel\n  method: post\n  operationId: requestCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/environments/{environment_id}/vehicles\n  method: get\n  operationId: getEnvironmentVehicleList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}\n  method: get\n  operationId: getEnvironmentVehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}\n  method: patch\n  operationId: patchEnvironmentVehicle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}/start\n  method: post\n  operationId: requestEnvironmentVehicleStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}/schedules\n  method: get\n  operationId: getEnvironmentVehicleScheduleList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}/schedules\n  method: post\n  operationId:\
  \ registerEnvironmentVehicleSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}/active_schedule\n  method: get\n  operationId: getEnvironmentVehicleActiveSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/available_vehicles\n  method: get\n  operationId: availableVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/environments/{environment_id}/vehicles/{vehicle_id}/doors_operate\n\
  \  method: post\n  operationId: operateEnvironmentVehicleDoors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ws\n  method: get\n  operationId: getRealtimeData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tieriv/agentic-access/tieriv-agentic-access.yml
summary_line: 19 operations · 6 acting
tags:
- Company
- Autonomous Driving
- Automotive
- Mobility
- Open Source
- Autoware
- Robotics
- Japan
---
