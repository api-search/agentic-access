---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: mediacaption-api-balance-api-openapi.yml
  format: yaml
  label: MediaCaption API Balance API
  slug: mediacaption-api-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-balance-api-openapi.yml
- filename: mediacaption-api-jobs-api-openapi.yml
  format: yaml
  label: MediaCaption API Jobs API
  slug: mediacaption-api-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-jobs-api-openapi.yml
- filename: mediacaption-api-transcriptions-api-openapi.yml
  format: yaml
  label: MediaCaption API Transcriptions API
  slug: mediacaption-api-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-transcriptions-api-openapi.yml
- filename: mediacaption-api-transcripts-api-openapi.yml
  format: yaml
  label: MediaCaption API Transcripts API
  slug: mediacaption-api-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-transcripts-api-openapi.yml
- filename: mediacaption-api-uploads-api-openapi.yml
  format: yaml
  label: MediaCaption API Uploads API
  slug: mediacaption-api-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-uploads-api-openapi.yml
- filename: mediacaption-api-user-api-openapi.yml
  format: yaml
  label: MediaCaption API User API
  slug: mediacaption-api-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-user-api-openapi.yml
- filename: mediacaption-api-webhooks-api-openapi.yml
  format: yaml
  label: MediaCaption API Webhooks API
  slug: mediacaption-api-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediacaption-api/openapi/mediacaption-api-webhooks-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MediaCaption API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'MediaCaption API exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MediaCaption API
provider_slug: mediacaption-api
slug: mediacaption-api-agentic-access
source_filename: mediacaption-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/mediacaption-api-balance-api-openapi.yml, openapi/mediacaption-api-jobs-api-openapi.yml,\n  openapi/mediacaption-api-transcriptions-api-openapi.yml, openapi/mediacaption-api-transcripts-api-openapi.yml,\n  openapi/mediacaption-api-uploads-api-openapi.yml, openapi/mediacaption-api-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /transcripts/bulk\n  method: post\n  operationId: createBulkTranscriptJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions\n  method: post\n  operationId: createCloudTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transcriptions/{id}\n  method: get\n  operationId: getTranscription\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcripts\n  method: post\n  operationId: createTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcripts/bulk\n  method: post\n  operationId: createBulkTranscriptJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}\n  method: get\n  operationId: getUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads/{id}\n  method: delete\n  operationId: cancelUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/parts\n  method: post\n  operationId: createUploadPartUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/complete\n\
  \  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/{id}/resume\n  method: post\n  operationId: resumeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mediacaption-api/agentic-access/mediacaption-api-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- YouTube
- Transcription
- Captions
- Subtitles
- Video
- REST
- OpenAPI
- Webhook
- Speech-to-Text
- Media
- Developer Tools
---
