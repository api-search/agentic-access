---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: scriptivox-com-account-api-openapi.yml
  format: yaml
  label: Scriptivox Account API
  slug: scriptivox-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-account-api-openapi.yml
- filename: scriptivox-com-discovery-api-openapi.yml
  format: yaml
  label: Scriptivox Discovery API
  slug: scriptivox-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-discovery-api-openapi.yml
- filename: scriptivox-com-feedback-api-openapi.yml
  format: yaml
  label: Scriptivox Feedback API
  slug: scriptivox-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-feedback-api-openapi.yml
- filename: scriptivox-com-status-api-openapi.yml
  format: yaml
  label: Scriptivox Status API
  slug: scriptivox-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-status-api-openapi.yml
- filename: scriptivox-com-transcriptions-api-openapi.yml
  format: yaml
  label: Scriptivox Transcriptions API
  slug: scriptivox-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-transcriptions-api-openapi.yml
- filename: scriptivox-com-uploads-api-openapi.yml
  format: yaml
  label: Scriptivox Uploads API
  slug: scriptivox-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-uploads-api-openapi.yml
- filename: scriptivox-com-webhooks-api-openapi.yml
  format: yaml
  label: Scriptivox Webhooks API
  slug: scriptivox-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptivox-com/openapi/scriptivox-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scriptivox Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transcribe/{id}/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transcribe/{id}/webhook/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/test
operation_count: 12
overview: 'Scriptivox exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scriptivox
provider_slug: scriptivox-com
slug: scriptivox-com-agentic-access
source_filename: scriptivox-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scriptivox-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    write: 4\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getServiceDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getServiceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upload\n  method:\
  \ post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe/{id}\n  method: get\n  operationId: getTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcribe/{id}\n  method: delete\n  operationId: deleteTranscription\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe/{id}/cancel\n  method: post\n  operationId: cancelTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe/{id}/webhook/resend\n  method: post\n  operationId: resendTranscriptionWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/transcribe/{id}/feedback\n  method: post\n  operationId: sendTranscriptionFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/test\n  method: post\n  operationId: sendTestWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcriptions\n  method: get\n  operationId: listTranscriptions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scriptivox-com/agentic-access/scriptivox-com-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Artificial Intelligence
- Transcription
- Audio
- Video
- Developer API
---
