---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 12
api_specs:
- filename: aimlapi-api-key-management-api-openapi.yml
  format: yaml
  label: AIMLAPI API Key Management API
  slug: aimlapi-api-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-api-key-management-api-openapi.yml
- filename: aimlapi-assistants-api-openapi.yml
  format: yaml
  label: AIMLAPI Assistants API
  slug: aimlapi-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-assistants-api-openapi.yml
- filename: aimlapi-images-api-openapi.yml
  format: yaml
  label: AIMLAPI Images API
  slug: aimlapi-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-images-api-openapi.yml
- filename: aimlapi-models-api-openapi.yml
  format: yaml
  label: AIMLAPI Models API
  slug: aimlapi-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-models-api-openapi.yml
- filename: aimlapi-threads-api-openapi.yml
  format: yaml
  label: AIMLAPI Threads API
  slug: aimlapi-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-threads-api-openapi.yml
- filename: aimlapi-threads-messages-api-openapi.yml
  format: yaml
  label: AIMLAPI Threads > Messages API
  slug: aimlapi-threads-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-threads-messages-api-openapi.yml
- filename: aimlapi-threads-runs-api-openapi.yml
  format: yaml
  label: AIMLAPI Threads > Runs API
  slug: aimlapi-threads-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-threads-runs-api-openapi.yml
- filename: aimlapi-voice-api-openapi.yml
  format: yaml
  label: AIMLAPI Voice API
  slug: aimlapi-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-voice-api-openapi.yml
- filename: aimlapi-wip-completions-api-openapi.yml
  format: yaml
  label: AIMLAPI [WIP] Completions API
  slug: aimlapi-wip-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-wip-completions-api-openapi.yml
- filename: aimlapi-batches-api-openapi.yml
  format: yaml
  label: AIMLAPI Batches API
  slug: aimlapi-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-batches-api-openapi.yml
- filename: aimlapi-embeddings-api-openapi.yml
  format: yaml
  label: AIMLAPI Embeddings API
  slug: aimlapi-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-embeddings-api-openapi.yml
- filename: aimlapi-generate-api-openapi.yml
  format: yaml
  label: AIMLAPI Generate API
  slug: aimlapi-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-generate-api-openapi.yml
- filename: aimlapi-messages-api-openapi.yml
  format: yaml
  label: AIMLAPI Messages API
  slug: aimlapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-messages-api-openapi.yml
- filename: aimlapi-ocr-api-openapi.yml
  format: yaml
  label: AIMLAPI Ocr API
  slug: aimlapi-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-ocr-api-openapi.yml
- filename: aimlapi-responses-api-openapi.yml
  format: yaml
  label: AIMLAPI Responses API
  slug: aimlapi-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-responses-api-openapi.yml
- filename: aimlapi-stt-api-openapi.yml
  format: yaml
  label: AIMLAPI Stt API
  slug: aimlapi-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-stt-api-openapi.yml
- filename: aimlapi-tts-api-openapi.yml
  format: yaml
  label: AIMLAPI Tts API
  slug: aimlapi-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-tts-api-openapi.yml
- filename: aimlapi-video-api-openapi.yml
  format: yaml
  label: AIMLAPI Video API
  slug: aimlapi-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-video-api-openapi.yml
- filename: aimlapi-chat-completions-api-openapi.yml
  format: yaml
  label: AIMLAPI Chat Completions API
  slug: aimlapi-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aimlapi/openapi/aimlapi-chat-completions-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AIMLAPI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api-keys/{id}/disable
operation_count: 40
overview: 'AIMLAPI exposes 40 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 27 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AIMLAPI
provider_slug: aimlapi
slug: aimlapi-agentic-access
source_filename: aimlapi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aimlapi-api-key-management-api-openapi.yml, openapi/aimlapi-assistants-api-openapi.yml,\n  openapi/aimlapi-batches-api-openapi.yml, openapi/aimlapi-chat-completions-api-openapi.yml,\n  openapi/aimlapi-embeddings-api-openapi.yml, openapi/aimlapi-generate-api-openapi.yml, openapi/aimlapi-images-api-openapi.yml,\n  openapi/aimlapi-messages-api-openapi.yml, openapi/aimlapi-models-api-openapi.yml, openapi/aimlapi-ocr-api-openapi.yml,\n  openapi/aimlapi-responses-api-openapi.yml, openapi/aimlapi-stt-api-openapi.yml, openapi/aimlapi-threads-api-openapi.yml,\n  openapi/aimlapi-threads-messages-api-openapi.yml, openapi/aimlapi-threads-runs-api-openapi.yml,\n  openapi/aimlapi-tts-api-openapi.yml, openapi/aimlapi-video-api-openapi.yml, openapi/aimlapi-voice-api-openapi.yml,\n  openapi/aimlapi-wip-completions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI.\
  \ A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 28\n    connected: 12\n  by_consequence:\n    safety-critical: 1\n    write: 27\n    read: 12\n  human_in_the_loop_required: 1\noperations:\n- path: /api-keys/{id}/disable\n  method: put\n  operationId: putApiKeysByIdDisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api-keys/{id}/enable\n  method: put\n  operationId: putApiKeysByIdEnable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assistants\n  method: get\n  operationId: getAssistants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistants\n  method: post\n  operationId: postAssistants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assistants/{assistantId}\n  method: get\n  operationId: getAssistantsByAssistantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assistants/{assistantId}\n  method: post\n  operationId: postAssistantsByAssistantId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: post\n  operationId: _v1_batches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: get\n  operationId: getV1Batches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/cancel/:batch_id\n  method: post\n  operationId: _v1_batches_cancel_:batch_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: _v1_chat_completions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: post\n  operationId: postChatCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings\n  method: post\n  operationId: _v1_embeddings\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/generate/audio\n  method: post\n  operationId: _v2_generate_audio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/generate/audio\n  method: get\n  operationId: getV2GenerateAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/generate/audio/preprocess\n  method: post\n  operationId: _v2_generate_audio_preprocess\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/generations\n  method: post\n  operationId: _v1_images_generations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/edits\n  method: post\n  operationId: _v1_images_edits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images/generations\n  method: post\n  operationId: postImagesGenerations\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: _v1_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: getModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ocr\n  method: post\n  operationId: _v1_ocr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: _v1_responses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses/:response_id\n  method: get\n  operationId: _v1_responses_:response_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stt/create\n  method: post\n  operationId: _v1_stt_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stt/:generation_id\n  method: get\n  operationId: _v1_stt_:generation_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads\n  method: post\n  operationId: postThreads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/messages\n  method: get\n  operationId: getThreadsByThreadIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}/messages\n  method: post\n  operationId: postThreadsByThreadIdMessages\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/messages/{messageId}\n  method: get\n  operationId: getThreadsByThreadIdMessagesByMessageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}/messages/{messageId}\n  method: post\n  operationId: postThreadsByThreadIdMessagesByMessageId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/runs\n  method: get\n  operationId:\
  \ getThreadsByThreadIdRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{threadId}/runs\n  method: post\n  operationId: postThreadsByThreadIdRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/runs/{runId}\n  method: post\n  operationId: postThreadsByThreadIdRunsByRunId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{threadId}/runs/{runId}\n  method: get\n  operationId: getThreadsByThreadIdRunsByRunId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tts\n  method: post\n  operationId: _v1_tts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/video/generations\n  method: post\n  operationId: _v2_video_generations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/video/generations\n  method: get\n  operationId: getV2VideoGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stt\n  method: post\n  operationId: postStt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts\n  method: post\n  operationId: postTts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /completions\n  method: post\n  operationId: postCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aimlapi/agentic-access/aimlapi-agentic-access.yml
summary_line: 40 operations · 28 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Machine Learning
- AI Models
- LLM
- Image Generation
- Video Generation
- Speech
- Embeddings
- API Gateway
- Developer Tools
---
