---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 11
api_specs:
- filename: alai-external-api-api-openapi.yml
  format: yaml
  label: Alai External API
  slug: alai-external-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-external-api-api-openapi.yml
- filename: alai-modern-slides-api-api-openapi.yml
  format: yaml
  label: Alai Modern Slides API
  slug: alai-modern-slides-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-modern-slides-api-api-openapi.yml
consequence_counts:
  read: 11
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Alai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Alai exposes 25 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Alai
provider_slug: alai
slug: alai-agentic-access
source_filename: alai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/alai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 11\n    acting: 14\n  by_consequence:\n    read: 11\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/ping\n  method: get\n  operationId: ping_api_v1_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/presentations\n  method: get\n  operationId: get_presentations_api_v1_presentations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/themes\n  method: get\n  operationId: get_themes_api_v1_themes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vibes\n  method: get\n  operationId: get_vibes_api_v1_vibes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/upload-images\n  method: post\n  operationId: upload_images_api_v1_upload_images_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generations\n  method: post\n  operationId: generate_presentation_api_v1_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generations/{generation_id}\n  method: get\n  operationId: get_generation_status_api_v1_generations__generation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/presentations/{presentation_id}/slides\n  method: post\n  operationId: create_slide_api_v1_presentations__presentation_id__slides_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/presentations/{presentation_id}/slides/{slide_id}\n  method:\
  \ delete\n  operationId: delete_slide_api_v1_presentations__presentation_id__slides__slide_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/presentations/{presentation_id}/exports\n  method: post\n  operationId: export_presentation_api_v1_presentations__presentation_id__exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/presentations/{presentation_id}/transcripts\n  method: post\n  operationId: generate_transcripts_api_v1_presentations__presentation_id__transcripts_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/presentations/{presentation_id}\n  method: delete\n  operationId: delete_presentation_api_v1_presentations__presentation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/ping\n  method: get\n  operationId: ping_api_modern_v1_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/models\n  method: get\n  operationId: list_models_api_modern_v1_models_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/design-systems\n  method: get\n  operationId: list_design_systems_api_modern_v1_design_systems_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/presentations\n  method: get\n  operationId: list_presentations_api_modern_v1_presentations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/presentations\n  method: post\n  operationId: create_presentation_api_modern_v1_presentations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/presentations/{presentation_id}\n  method: get\n  operationId: get_presentation_api_modern_v1_presentations__presentation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/presentations/{presentation_id}\n  method: delete\n  operationId: delete_presentation_api_modern_v1_presentations__presentation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/presentations/{presentation_id}/assets\n  method: post\n  operationId: upload_assets_api_modern_v1_presentations__presentation_id__assets_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/presentations/{presentation_id}/generate\n  method: post\n  operationId: generate_presentation_api_modern_v1_presentations__presentation_id__generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/presentations/{presentation_id}/edits\n  method: post\n  operationId: edit_presentation_api_modern_v1_presentations__presentation_id__edits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/presentations/{presentation_id}/exports\n  method: post\n  operationId: export_presentation_api_modern_v1_presentations__presentation_id__exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/modern/v1/operations/{operation_id}\n  method: get\n  operationId: get_operation_api_modern_v1_operations__operation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/modern/v1/operations/{operation_id}/cancel\n  method: post\n  operationId: cancel_operation_api_modern_v1_operations__operation_id__cancel_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/alai/agentic-access/alai-agentic-access.yml
summary_line: 25 operations · 14 acting
tags:
- Artificial Intelligence
- Presentation
- Software-as-a-Service
- Productivity
- Design
---
