---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: voicelabs-now-openapi-generated.yml
  format: yaml
  label: VoiceLabs API
  slug: voicelabs-now-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/_ae-authored/voicelabs-now-openapi-generated.yml
- filename: voicelabs-now-generation-api-openapi.yml
  format: yaml
  label: VoiceLabs Generation API
  slug: voicelabs-now-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-generation-api-openapi.yml
- filename: voicelabs-now-voice-cloning-api-openapi.yml
  format: yaml
  label: VoiceLabs Voice cloning API
  slug: voicelabs-now-voice-cloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voice-cloning-api-openapi.yml
- filename: voicelabs-now-voices-history-api-openapi.yml
  format: yaml
  label: VoiceLabs Voices & history API
  slug: voicelabs-now-voices-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicelabs-now/openapi/voicelabs-now-voices-history-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VoiceLabs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'VoiceLabs exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VoiceLabs
provider_slug: voicelabs-now
slug: voicelabs-now-agentic-access
source_filename: voicelabs-now-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/voicelabs-now-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - voice:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/captures\n  method: get\n  operationId: listCaptures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - voice:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/generations/{generationId}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - voice:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - voice:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/speech\n  method: post\n  operationId: createOpenAiSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - voice:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - voice:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/default\n  method: post\n  operationId: ensureDefaultVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - voice:generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/clone\n  method: post\n  operationId: cloneVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - voice:clone\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/{generationId}\n  method: get\n  operationId: getGenerationAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/voicelabs-now/agentic-access/voicelabs-now-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Text-to-Speech
- Voice Cloning
- AI Studio
- Browser-Based
- Cloud GPU
- Synthetic Audio
---
