---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: suanlinfang-cn-default-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 通用端点 API
  slug: suanlinfang-cn-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-default-api-openapi.yml
- filename: suanlinfang-cn-image-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 图片生成（Image） API
  slug: suanlinfang-cn-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-image-api-openapi.yml
- filename: suanlinfang-cn-stt-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音识别（STT） API
  slug: suanlinfang-cn-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-stt-api-openapi.yml
- filename: suanlinfang-cn-tts-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 语音合成（TTS） API
  slug: suanlinfang-cn-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-tts-api-openapi.yml
- filename: suanlinfang-cn-video-api-openapi.yml
  format: yaml
  label: SuanLinFang AI Capabilities 视频生成（Video） API
  slug: suanlinfang-cn-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suanlinfang-cn/openapi/suanlinfang-cn-video-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SuanLinFang AI Capabilities Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'SuanLinFang AI Capabilities exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SuanLinFang AI Capabilities
provider_slug: suanlinfang-cn
slug: suanlinfang-cn-agentic-access
source_filename: suanlinfang-cn-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/suanlinfang-cn-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 9\n    acting: 8\n  by_consequence:\n    read: 9\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /{product}/models\n  method: get\n  operationId: listProductModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{product}/upload-tickets\n  method: post\n  operationId: createUploadTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{product}/tasks/{taskNo}\n  method: get\n  operationId: getAsyncTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{product}/tasks/batch\n  method: get\n  operationId: batchGetAsyncTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{product}/history\n  method: get\n  operationId: listProductHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-key/balance\n  method: get\n  operationId: getApiKeyBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api-key/verify\n  method: get\n  operationId: verifyApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/voices\n  method: get\n  operationId: listTtsVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/voice-tags\n  method: get\n  operationId: listTtsVoiceTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/estimate\n  method: post\n  operationId: estimateTtsCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts\n  method: post\n  operationId: synthesizeSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/tasks\n  method: post\n  operationId: submitTtsTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/url\n  method: post\n  operationId: transcribeAudioByUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/file\n  method: post\n  operationId: transcribeAudioByFile\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/tasks\n  method: post\n  operationId: submitSttTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image/tasks\n  method: post\n  operationId: submitImageTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /video/tasks\n  method: post\n  operationId: submitVideoTask\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/suanlinfang-cn/agentic-access/suanlinfang-cn-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
---
