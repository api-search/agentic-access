---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 5
api_specs:
- filename: stellon-labs-models-api-openapi.yml
  format: yaml
  label: Stellon Labs Models API
  slug: stellon-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-models-api-openapi.yml
- filename: stellon-labs-realtime-api-openapi.yml
  format: yaml
  label: Stellon Labs Realtime API
  slug: stellon-labs-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-realtime-api-openapi.yml
- filename: stellon-labs-speech-to-text-api-openapi.yml
  format: yaml
  label: Stellon Labs Speech to text API
  slug: stellon-labs-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-speech-to-text-api-openapi.yml
- filename: stellon-labs-text-to-speech-api-openapi.yml
  format: yaml
  label: Stellon Labs Text to speech API
  slug: stellon-labs-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stellon-labs/openapi/stellon-labs-text-to-speech-api-openapi.yml
consequence_counts:
  read: 5
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stellon Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Stellon Labs exposes 14 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stellon Labs
provider_slug: stellon-labs
slug: stellon-labs-agentic-access
source_filename: stellon-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/stellon-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 5\n    acting: 9\n  by_consequence:\n    read: 5\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model}\n  method: get\n  operationId: retrieveModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices\n  method: get\n  operationId: listVoices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/voice_consents\n  method: post\n  operationId: createVoiceConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/voice_consents\n  method: get\n  operationId: listVoiceConsents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/voice_consents/{consent_id}\n  method: get\n  operationId: retrieveVoiceConsent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/voice_consents/{consent_id}\n  method: post\n  operationId: updateVoiceConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /audio/voice_consents/{consent_id}\n  method: delete\n  operationId: deleteVoiceConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/voices\n  method: post\n  operationId: createVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/voices/{voice_id}\n  method: delete\n  operationId: deleteVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime/client_secrets\n  method: post\n  operationId: createRealtimeClientSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime/calls\n  method: post\n  operationId: createRealtimeCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stellon-labs/agentic-access/stellon-labs-agentic-access.yml
summary_line: 14 operations · 9 acting
tags:
- Company
- Artificial Intelligence
- Text-to-Speech
- Speech-to-Text
- Voice
- Voice Cloning
- Edge AI
- Machine Learning
- Real-Time
- Open Weights
---
