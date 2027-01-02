---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: aqua-voice-customizations-api-openapi.yml
  format: yaml
  label: Aqua Voice Customizations API
  slug: aqua-voice-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-customizations-api-openapi.yml
- filename: aqua-voice-dictation-api-openapi.yml
  format: yaml
  label: Aqua Voice Dictation API
  slug: aqua-voice-dictation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-dictation-api-openapi.yml
- filename: aqua-voice-principal-api-openapi.yml
  format: yaml
  label: Aqua Voice Principal API
  slug: aqua-voice-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-principal-api-openapi.yml
- filename: aqua-voice-sessions-api-openapi.yml
  format: yaml
  label: Aqua Voice Sessions API
  slug: aqua-voice-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-sessions-api-openapi.yml
- filename: aqua-voice-settings-api-openapi.yml
  format: yaml
  label: Aqua Voice Settings API
  slug: aqua-voice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-settings-api-openapi.yml
- filename: aqua-voice-transcription-api-openapi.yml
  format: yaml
  label: Aqua Voice Transcription API
  slug: aqua-voice-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqua-voice/openapi/aqua-voice-transcription-api-openapi.yml
consequence_counts:
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aqua Voice Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Aqua Voice exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aqua Voice
provider_slug: aqua-voice
slug: aqua-voice-agentic-access
source_filename: aqua-voice-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/aqua-voice-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 11\n    acting: 7\n  by_consequence:\n    read: 11\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getPrincipal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dictations\n  method: post\n  operationId: createDictation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}/transcript\n  method: get\n  operationId: getSessionTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}/screenshots/{screenshot_id}\n  method: get\n  operationId: getSessionScreenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /sessions/{session_id}/feedback\n  method: post\n  operationId: setSessionFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/{session_id}/feedback\n  method: delete\n  operationId: clearSessionFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customizations\n  method: get\n  operationId: getCustomizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customizations\n  method: patch\n\
  \  operationId: updateCustomizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: patch\n  operationId: updateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcription-jobs\n  method: post\n  operationId: createTranscriptionJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcription-jobs/{job_id}\n  method: get\n  operationId: getTranscriptionJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audio/transcription-jobs/{job_id}/result\n  method: get\n  operationId: getTranscriptionJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aqua-voice/agentic-access/aqua-voice-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Company
- Voice
- Dictation
- Speech-to-Text
- Transcription
- Artificial Intelligence
- MCP
- Productivity
---
