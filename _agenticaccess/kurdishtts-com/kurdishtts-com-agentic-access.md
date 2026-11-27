---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: kurdishtts-com-stt-api-openapi.yml
  format: yaml
  label: Kurdish TTS STT API
  slug: kurdishtts-com-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurdishtts-com/openapi/kurdishtts-com-stt-api-openapi.yml
- filename: kurdishtts-com-tts-api-openapi.yml
  format: yaml
  label: Kurdish TTS TTS API
  slug: kurdishtts-com-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurdishtts-com/openapi/kurdishtts-com-tts-api-openapi.yml
- filename: kurdishtts-com-voices-api-openapi.yml
  format: yaml
  label: Kurdish TTS Voices API
  slug: kurdishtts-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kurdishtts-com/openapi/kurdishtts-com-voices-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kurdish TTS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Kurdish TTS exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kurdish TTS
provider_slug: kurdishtts-com
slug: kurdishtts-com-agentic-access
source_filename: kurdishtts-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/kurdishtts-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tts-proxy\n  method: post\n  operationId: synthesizeSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tts-stream\n  method: post\n  operationId: streamSpeech\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stt-proxy\n  method: post\n  operationId: transcribeAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stt-stream-connect\n  method: post\n  operationId: startStreamingTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/get-speakers\n  method: get\n  operationId:\
  \ listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kurdishtts-com/agentic-access/kurdishtts-com-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Kurdish
- Text-to-Speech
- Speech-to-Text
- Voice Chat
- Artificial Intelligence
---
