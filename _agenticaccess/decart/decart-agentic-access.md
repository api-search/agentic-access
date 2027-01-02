---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 6
api_specs:
- filename: decart-client-api-openapi.yml
  format: yaml
  label: Decart Client API
  slug: decart-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-client-api-openapi.yml
- filename: decart-files-api-openapi.yml
  format: yaml
  label: Decart Files API
  slug: decart-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-files-api-openapi.yml
- filename: decart-generate-api-openapi.yml
  format: yaml
  label: Decart Generate API
  slug: decart-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-generate-api-openapi.yml
- filename: decart-jobs-api-openapi.yml
  format: yaml
  label: Decart Jobs API
  slug: decart-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-jobs-api-openapi.yml
- filename: decart-models-api-openapi.yml
  format: yaml
  label: Decart Models API
  slug: decart-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-models-api-openapi.yml
- filename: decart-realtime-api-openapi.yml
  format: yaml
  label: Decart Realtime API
  slug: decart-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-realtime-api-openapi.yml
consequence_counts:
  read: 6
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Decart Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Decart exposes 20 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Decart
provider_slug: decart
slug: decart-agentic-access
source_filename: decart-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/decart-client-api-openapi.yml, openapi/decart-files-api-openapi.yml, openapi/decart-generate-api-openapi.yml,\n  openapi/decart-jobs-api-openapi.yml, openapi/decart-models-api-openapi.yml, openapi/decart-realtime-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 14\n    connected: 6\n  by_consequence:\n    write: 14\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/client/tokens\n  method: post\n  operationId: create_client_token_v1_client_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files\n  method: get\n  operationId: list_files_v1_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files\n  method: post\n  operationId: upload_file_v1_files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}\n  method: get\n  operationId: get_file_metadata_v1_files__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{file_id}\n  method: delete\n  operationId: delete_file_v1_files__file_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/by-md5/{md5}\n  method: get\n  operationId: get_file_by_md5_v1_files_by_md5__md5__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generate/lucy-image-2\n  method: post\n  operationId: lucy_image_2_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generate/lucy-image-latest\n  method: post\n  operationId: lucy_image_latest_generate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-restyle-2\n  method: post\n  operationId: lucy_restyle_2_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-2.5\n  method: post\n  operationId: lucy_2_5_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-2.1\n  method:\
  \ post\n  operationId: lucy_2_1_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-vton-3.5\n  method: post\n  operationId: lucy_vton_3_5_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-vton-3.6\n  method: post\n  operationId: lucy_vton_3_6_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/content\n  method: get\n  operationId: get_job_content_v1_jobs__job_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/lucy-latest\n  method: post\n  operationId: lucy_latest_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-vton-latest\n  method: post\n  operationId: lucy_vton_latest_job\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/lucy-restyle-latest\n  method: post\n  operationId: lucy_restyle_latest_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models/resolve\n  method: post\n  operationId: resolve_model_aliases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/realtime/quota\n  method: get\n\
  \  operationId: get_realtime_quota_v1_realtime_quota_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/decart/agentic-access/decart-agentic-access.yml
summary_line: 20 operations · 14 acting
tags:
- Artificial Intelligence
- Machine Learning
- Video
- Video Generation
- Video Editing
- Image Editing
- Real-Time
- Generative AI
- World Models
- Streaming
- WebRTC
- Media
- Developer Tools
- Company
- A2A
---
