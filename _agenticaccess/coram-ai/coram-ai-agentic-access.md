---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 21
api_specs:
- filename: coram-ai-alerts-api-openapi.yml
  format: yaml
  label: Coram Ai Alerts API
  slug: coram-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-alerts-api-openapi.yml
- filename: coram-ai-camera-groups-api-openapi.yml
  format: yaml
  label: Coram Ai Camera Groups API
  slug: coram-ai-camera-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-camera-groups-api-openapi.yml
- filename: coram-ai-cameras-api-openapi.yml
  format: yaml
  label: Coram Ai Cameras API
  slug: coram-ai-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-cameras-api-openapi.yml
- filename: coram-ai-doors-api-openapi.yml
  format: yaml
  label: Coram Ai Doors API
  slug: coram-ai-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-doors-api-openapi.yml
- filename: coram-ai-events-api-openapi.yml
  format: yaml
  label: Coram Ai Events API
  slug: coram-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-events-api-openapi.yml
- filename: coram-ai-locations-api-openapi.yml
  format: yaml
  label: Coram Ai Locations API
  slug: coram-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-locations-api-openapi.yml
- filename: coram-ai-nvrs-api-openapi.yml
  format: yaml
  label: Coram Ai Nvrs API
  slug: coram-ai-nvrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-nvrs-api-openapi.yml
- filename: coram-ai-reunification-api-openapi.yml
  format: yaml
  label: Coram Ai Reunification API
  slug: coram-ai-reunification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-reunification-api-openapi.yml
- filename: coram-ai-credentials-api-openapi.yml
  format: yaml
  label: Coram Ai Credentials API
  slug: coram-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-credentials-api-openapi.yml
- filename: coram-ai-permissions-api-openapi.yml
  format: yaml
  label: Coram Ai Permissions API
  slug: coram-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-permissions-api-openapi.yml
- filename: coram-ai-archives-api-openapi.yml
  format: yaml
  label: Coram Ai Archives API
  slug: coram-ai-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-archives-api-openapi.yml
- filename: coram-ai-downloads-api-openapi.yml
  format: yaml
  label: Coram Ai Downloads API
  slug: coram-ai-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-downloads-api-openapi.yml
- filename: coram-ai-face-profiles-api-openapi.yml
  format: yaml
  label: Coram Ai Face Profiles API
  slug: coram-ai-face-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-face-profiles-api-openapi.yml
- filename: coram-ai-webhooks-api-openapi.yml
  format: yaml
  label: Coram Ai Webhooks API
  slug: coram-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 8
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Coram AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/access-control/credentials/{id}/card
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/access-control/credentials/{id}/card
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/access-control/credentials/{id}/pin
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/access-control/credentials/{id}/pin
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access-control/doors/{door_id}/unlock
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/access-control/permissions
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/access-control/permissions/{permission_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/access-control/permissions/{permission_id}
operation_count: 44
overview: 'Coram AI exposes 44 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 15 write, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coram AI
provider_slug: coram-ai
slug: coram-ai-agentic-access
source_filename: coram-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coram-ai-alerts-api-openapi.yml, openapi/coram-ai-camera-groups-api-openapi.yml,\n  openapi/coram-ai-cameras-api-openapi.yml, openapi/coram-ai-credentials-api-openapi.yml, openapi/coram-ai-doors-api-openapi.yml,\n  openapi/coram-ai-events-api-openapi.yml, openapi/coram-ai-locations-api-openapi.yml, openapi/coram-ai-nvrs-api-openapi.yml,\n  openapi/coram-ai-permissions-api-openapi.yml, openapi/coram-ai-reunification-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 21\n    acting: 23\n  by_consequence:\n    read: 21\n    write: 15\n    safety-critical: 8\n  human_in_the_loop_required: 8\noperations:\n- path: /v1/alerts/{alert_event_id}/clip\n\
  \  method: get\n  operationId: get_alert_clip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/{alert_event_id}/feedback\n  method: get\n  operationId: get_firearm_alert_feedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/{alert_event_id}/feedback\n  method: put\n  operationId: submit_firearm_alert_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alerts/{alert_event_id}/details\n  method: get\n  operationId: get_alert_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/firearm\n  method: get\n  operationId: list_firearm_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/firearm\n  method: post\n  operationId: create_firearm_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alerts/firearm/{firearm_alert_id}\n  method: get\n  operationId: get_firearm_alert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/firearm/{firearm_alert_id}\n  method: delete\n  operationId: delete_firearm_alert\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alerts/firearm/{firearm_alert_id}\n  method: patch\n  operationId: update_firearm_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/alerts/firearm/events\n  method: get\n  operationId: list_firearm_alert_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/{alert_event_id}/clip.mp4\n  method: get\n  operationId: get_alert_clip_mp4\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alerts/{alert_event_id}/thumbnail\n  method: get\n  operationId: get_alert_thumbnail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/camera-groups\n  method: get\n  operationId: list_camera_groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/camera-groups\n  method: post\n  operationId: create_camera_group\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras\n  method: get\n  operationId: list_cameras\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cameras\n  method: post\n  operationId: register_cameras\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras\n  method: delete\n  operationId: delete_cameras\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras\n  method: patch\n  operationId: update_cameras\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras/delete\n  method: post\n  operationId: delete_cameras_via_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cameras/move\n  method: post\n  operationId: move_cameras\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access-control/credentials\n  method: get\n  operationId: list_access_control_credentials\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/credentials/{id}/card\n  method: put\n  operationId: assign_access_control_credential_card\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/credentials/{id}/card\n  method: delete\n  operationId: remove_access_control_credential_card\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /v1/access-control/credentials/{id}/pin\n  method: put\n  operationId: assign_access_control_credential_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/credentials/{id}/pin\n  method: delete\n  operationId: remove_access_control_credential_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/doors\n  method: get\n  operationId: list_access_control_doors\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/doors/{door_id}/unlock\n  method: post\n  operationId: unlock_access_control_door\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/events/{event_id}/clip\n  method: get\n  operationId: GetEventClip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/events\n  method: get\n  operationId: list_access_control_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/locations\n  method: get\n  operationId: list_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations\n  method: post\n  operationId: create_locations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nvrs\n  method: get\n  operationId: list_nvrs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nvrs\n  method: post\n  operationId: register_nvrs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nvrs/ping\n  method: post\n  operationId: ping_nvr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nvrs/speedtest\n  method: post\n  operationId: speedtest_nvr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nvrs/status\n  method: get\n  operationId: list_nvr_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/nvrs/metrics\n  method: get\n  operationId: list_nvr_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/permissions\n  method: get\n  operationId: list_access_control_permissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/permissions\n  method: post\n  operationId: create_access_control_permission\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/permissions/{permission_id}\n  method: get\n  operationId: get_access_control_permission\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access-control/permissions/{permission_id}\n  method: put\n  operationId: update_access_control_permission\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/access-control/permissions/{permission_id}\n  method: delete\n  operationId: delete_access_control_permission\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n  \
  \  audit: required\n- path: /v1/reunification/imports\n  method: post\n  operationId: create_reunification_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reunification/imports/status\n  method: get\n  operationId: get_reunification_import_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coram-ai/agentic-access/coram-ai-agentic-access.yml
summary_line: 44 operations · 23 acting · 8 human-in-the-loop
tags:
- Company
- Physical Security
- Video Surveillance
- Access Control
- Artificial Intelligence
- Security Cameras
- Emergency Management
- Computer Vision
---
