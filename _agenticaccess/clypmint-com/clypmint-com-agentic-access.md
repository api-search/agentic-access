---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 12
api_specs:
- filename: clypmint-com-assets-api-openapi.yml
  format: yaml
  label: Clypmint Assets API
  slug: clypmint-com-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-assets-api-openapi.yml
- filename: clypmint-com-content-plans-api-openapi.yml
  format: yaml
  label: Clypmint Content Plans API
  slug: clypmint-com-content-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-content-plans-api-openapi.yml
- filename: clypmint-com-me-api-openapi.yml
  format: yaml
  label: Clypmint Me API
  slug: clypmint-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-me-api-openapi.yml
- filename: clypmint-com-memory-api-openapi.yml
  format: yaml
  label: Clypmint Memory API
  slug: clypmint-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-memory-api-openapi.yml
- filename: clypmint-com-openapi-json-api-openapi.yml
  format: yaml
  label: Clypmint Openapi.json API
  slug: clypmint-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-openapi-json-api-openapi.yml
- filename: clypmint-com-schedule-api-openapi.yml
  format: yaml
  label: Clypmint Schedule API
  slug: clypmint-com-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-schedule-api-openapi.yml
- filename: clypmint-com-styles-api-openapi.yml
  format: yaml
  label: Clypmint Styles API
  slug: clypmint-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-styles-api-openapi.yml
- filename: clypmint-com-videos-api-openapi.yml
  format: yaml
  label: Clypmint Videos API
  slug: clypmint-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clypmint-com/openapi/clypmint-com-videos-api-openapi.yml
consequence_counts:
  read: 12
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clypmint Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Clypmint exposes 28 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clypmint
provider_slug: clypmint-com
slug: clypmint-com-agentic-access
source_filename: clypmint-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/clypmint-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 12\n    acting: 16\n  by_consequence:\n    read: 12\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /styles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styles\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /videos\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/changes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/edits\n  method: post\n  operationId: apply_edits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/captions\n  method: post\n  operationId: fix_captions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/activity\n  method: get\n  operationId: get_video_activity\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/thread\n  method: get\n  operationId: get_thread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/versions\n  method: get\n  operationId: list_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}/versions/{version_id}/restore\n  method: post\n  operationId: restore_version\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/outputs/{output_id}/asset\n  method: post\n  operationId:\
  \ save_clip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memory\n  method: post\n  operationId: remember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memory\n  method: get\n  operationId: list_memory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memory/{id}\n  method: delete\n  operationId: forget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/batch\n  method: post\n  operationId: create_videos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedule\n  method: post\n  operationId: schedule_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-plans\n  method: post\n  operationId: plan_content\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-plans/{id}/items\n  method: post\n  operationId: edit_content_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-plans/{id}/approve\n  method: post\n  operationId: approve_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-plans/{id}/post\n  method: post\n  operationId: post_content_plan\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content-plans/{id}\n  method: get\n  operationId: get_content_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/from-words\n  method: post\n  operationId: create_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/context\n  method: get\n  operationId: get_project_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: list_assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clypmint-com/agentic-access/clypmint-com-agentic-access.yml
summary_line: 28 operations · 16 acting
tags:
- Company
- AI Video Editing
- Video
- Generative AI
- Content Creation
- MCP
- Creator Tools
- Short-Form Video
---
