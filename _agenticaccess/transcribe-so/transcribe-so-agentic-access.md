---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 20
api_specs:
- filename: transcribe-so-account-api-openapi.yml
  format: yaml
  label: Transcribe.so Account API
  slug: transcribe-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-account-api-openapi.yml
- filename: transcribe-so-clips-api-openapi.yml
  format: yaml
  label: Transcribe.so Clips API
  slug: transcribe-so-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-clips-api-openapi.yml
- filename: transcribe-so-pipelines-api-openapi.yml
  format: yaml
  label: Transcribe.so Pipelines API
  slug: transcribe-so-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-pipelines-api-openapi.yml
- filename: transcribe-so-quotes-api-openapi.yml
  format: yaml
  label: Transcribe.so Quotes API
  slug: transcribe-so-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-quotes-api-openapi.yml
- filename: transcribe-so-realtime-api-openapi.yml
  format: yaml
  label: Transcribe.so Realtime API
  slug: transcribe-so-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-realtime-api-openapi.yml
- filename: transcribe-so-transcriptions-api-openapi.yml
  format: yaml
  label: Transcribe.so Transcriptions API
  slug: transcribe-so-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-transcriptions-api-openapi.yml
- filename: transcribe-so-translations-api-openapi.yml
  format: yaml
  label: Transcribe.so Translations API
  slug: transcribe-so-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-translations-api-openapi.yml
- filename: transcribe-so-uploads-api-openapi.yml
  format: yaml
  label: Transcribe.so Uploads API
  slug: transcribe-so-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-uploads-api-openapi.yml
- filename: transcribe-so-webhooks-api-openapi.yml
  format: yaml
  label: Transcribe.so Webhooks API
  slug: transcribe-so-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transcribe-so/openapi/transcribe-so-webhooks-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Transcribe.so Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/webhooks
operation_count: 37
overview: 'Transcribe.so exposes 37 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 16 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Transcribe.so
provider_slug: transcribe-so
slug: transcribe-so-agentic-access
source_filename: transcribe-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/transcribe-so-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 20\n    acting: 17\n  by_consequence:\n    read: 20\n    write: 16\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines\n  method: get\n  operationId: listPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads\n\
  \  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads/tus\n  method: post\n  operationId: createTusUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions\n  method: get\n  operationId: listTranscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}\n  method: get\n  operationId: getTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}\n  method: delete\n  operationId: deleteTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/result\n  method: get\n  operationId: getTranscriptionResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/timestamps\n\
  \  method: get\n  operationId: getTranscriptionTimestamps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/timestamps/regenerate\n  method: post\n  operationId: regeneratePostingChapters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/words\n  method: get\n  operationId: getTranscriptionWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/ask\n  method: post\n  operationId: askTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/ask/{qnaId}\n  method: delete\n  operationId: deleteTranscriptionQna\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/subtitles\n  method: get\n  operationId: getSubtitles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/search\n  method: get\n  operationId: searchTranscriptionSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/wait\n  method: get\n  operationId: waitForTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/retry\n  method: post\n  operationId: retryTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/clips\n  method: post\n  operationId: createClip\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/clips\n  method: get\n  operationId: listClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/clips/quote\n  method: get\n  operationId: getClipQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/clips/{clipId}\n  method: get\n  operationId: getClip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/translations\n\
  \  method: post\n  operationId: createTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transcriptions/{id}/translations\n  method: get\n  operationId: listTranslations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transcriptions/{id}/translations/{lang}\n  method: get\n  operationId: getTranslation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ask\n  method: post\n  operationId: askLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ask/{qnaId}\n  method: delete\n  operationId: deleteLibraryQna\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId:\
  \ getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/realtime/sessions\n  method: post\n  operationId: createRealtimeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/realtime/sessions/{id}\n  method: delete\n  operationId: endRealtimeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/realtime/sessions/{id}/resume\n\
  \  method: post\n  operationId: resumeRealtimeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/transcribe-so/agentic-access/transcribe-so-agentic-access.yml
summary_line: 37 operations · 17 acting · 1 human-in-the-loop
tags:
- Speech-to-Text
- Artificial Intelligence
- Transcription
- Developer Tools
---
