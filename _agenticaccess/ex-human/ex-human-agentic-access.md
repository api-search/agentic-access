---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 11
api_specs:
- filename: ex-human-animations-api-openapi.yml
  format: yaml
  label: Ex-Human Animations API
  slug: ex-human-animations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-animations-api-openapi.yml
- filename: ex-human-chatbot-api-openapi.yml
  format: yaml
  label: Ex-Human Chatbot API
  slug: ex-human-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-chatbot-api-openapi.yml
- filename: ex-human-image-generation-api-openapi.yml
  format: yaml
  label: Ex-Human Image Generation API
  slug: ex-human-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-image-generation-api-openapi.yml
- filename: ex-human-text-to-speech-api-openapi.yml
  format: yaml
  label: Ex-Human Text to Speech API
  slug: ex-human-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-text-to-speech-api-openapi.yml
- filename: ex-human-admin-api-openapi.yml
  format: yaml
  label: Ex-Human Admin API
  slug: ex-human-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-admin-api-openapi.yml
- filename: ex-human-metrics-api-openapi.yml
  format: yaml
  label: Ex-Human Metrics API
  slug: ex-human-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-human/openapi/ex-human-metrics-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Ex-Human Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /user_admin/v2/statistics/{username}
operation_count: 23
overview: 'Ex-Human exposes 23 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ex-Human
provider_slug: ex-human
slug: ex-human-agentic-access
source_filename: ex-human-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ex-human-admin-api-openapi.yml, openapi/ex-human-animations-api-openapi.yml,\n  openapi/ex-human-chatbot-api-openapi.yml, openapi/ex-human-image-generation-api-openapi.yml,\n  openapi/ex-human-metrics-api-openapi.yml, openapi/ex-human-text-to-speech-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 11\n    acting: 12\n  by_consequence:\n    read: 11\n    safety-critical: 1\n    write: 11\n  human_in_the_loop_required: 1\noperations:\n- path: /user_admin/v2/api_key/{username}\n  method: get\n  operationId: get_api_key_for_username_user_admin_v2_api_key__username__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_admin/v2/statistics/{username}\n  method: get\n  operationId: get_statistics_user_admin_v2_statistics__username__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_admin/v2/statistics/{username}\n  method: delete\n  operationId: reset_statistics_user_admin_v2_statistics__username__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user_admin/v2/status/{username}\n  method: get\n  operationId: get_user_status_user_admin_v2_status__username__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_admin/v2/activate/{username}\n  method: post\n  operationId: activate_username_user_admin_v2_activate__username__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user_admin/v2/deactivate/{username}\n  method: post\n  operationId: deactivate_username_user_admin_v2_deactivate__username__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user_admin/v2/limits/{username}\n  method: put\n  operationId: set_limits_user_admin_v2_limits__username__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user_admin/v2/limits/{username}\n  method: get\n  operationId: get_limits_user_admin_v2_limits__username__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_admin/v2/limits/{username}\n  method: delete\n  operationId: delete_limits_user_admin_v2_limits__username__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations/v3/create_bot\n  method: post\n\
  \  operationId: create_bot_v3_animations_v3_create_bot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations/v3/generate_lipsync\n  method: post\n  operationId: generate_lipsync_v3_animations_v3_generate_lipsync_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animations/v3/generate_lipsync_from_audio\n  method: post\n  operationId: generate_lipsync_from_audio_v3_animations_v3_generate_lipsync_from_audio_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /animations/v3/jobs\n  method: post\n  operationId: create_animation_job_animations_v3_jobs_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations/v3/prolong_jobs\n  method: post\n  operationId: create_prolong_animation_job_animations_v3_prolong_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /animations/v3/jobs/{task_id}\n  method: get\n  operationId: get_animation_job_animations_v3_jobs__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chatbot/v2/get_smart_replies\n  method:\
  \ post\n  operationId: get_smart_replies_chatbot_v2_get_smart_replies_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chatbot/v3/response\n  method: post\n  operationId: get_response_chatbot_v3_response_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chatbot/v3/memory\n  method: delete\n  operationId: delete_memory_chatbot_v3_memory_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chatbot/v3/memory\n  method: get\n  operationId: get_memory_chatbot_v3_memory_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image/v1/generate_gallery_image\n  method: post\n  operationId: generate_gallery_image_image_v1_generate_gallery_image_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image/v1/generate_avatar\n  method: post\n  operationId: generate_avatar_image_v1_generate_avatar_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/v1/generate_speech\n  method: post\n  operationId: generate_speech_tts_v1_generate_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ex-human/agentic-access/ex-human-agentic-access.yml
summary_line: 23 operations · 12 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Conversational AI
- AI Companion
- Generative AI
- Text-to-Speech
- Image Generation
- Video Generation
- Avatars
- Multi-Modal
---
