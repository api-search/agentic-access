---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: apitally-openapi.yml
  format: yaml
  label: Apitally API
  slug: apitally-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitally/openapi/apitally-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Apitally Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Apitally exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Apitally
provider_slug: apitally
slug: apitally-agentic-access
source_filename: apitally-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/apitally-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/apps/{app_id}/annotations\n  method: get\n  operationId: list_annotations_v1_apps__app_id__annotations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/annotations\n  method: post\n  operationId: create_annotation_v1_apps__app_id__annotations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/annotations/{annotation_id}\n  method: patch\n  operationId: update_annotation_v1_apps__app_id__annotations__annotation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/annotations/{annotation_id}\n  method: delete\n  operationId: delete_annotation_v1_apps__app_id__annotations__annotation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps\n  method: get\n  operationId: list_apps_v1_apps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/consumers\n  method: get\n  operationId: list_consumers_v1_apps__app_id__consumers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/endpoints\n  method: get\n  operationId: list_endpoints_v1_apps__app_id__endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/traffic\n  method: get\n  operationId: get_traffic_v1_apps__app_id__traffic_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/request-logs\n  method: get\n  operationId: get_request_logs_v1_apps__app_id__request_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/request-logs/{request_uuid}\n  method: get\n  operationId: get_request_details_v1_apps__app_id__request_logs__request_uuid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team\n  method: get\n  operationId: get_team_v1_team_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apitally/agentic-access/apitally-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- API Monitoring
- Analytics
- SDK
- Observability
---
