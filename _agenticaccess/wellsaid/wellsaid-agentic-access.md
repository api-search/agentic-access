---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: wellsaid-clips-api-openapi.yml
  format: yaml
  label: WellSaid Labs Clips API
  slug: wellsaid-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-clips-api-openapi.yml
- filename: wellsaid-pronunciation-api-openapi.yml
  format: yaml
  label: WellSaid Labs Pronunciation API
  slug: wellsaid-pronunciation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-pronunciation-api-openapi.yml
- filename: wellsaid-text-to-speech-api-openapi.yml
  format: yaml
  label: WellSaid Labs Text-to-Speech API
  slug: wellsaid-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-text-to-speech-api-openapi.yml
- filename: wellsaid-voices-api-openapi.yml
  format: yaml
  label: WellSaid Labs Voices API
  slug: wellsaid-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-voices-api-openapi.yml
- filename: wellsaid-voice-avatars-api-openapi.yml
  format: yaml
  label: WellSaid Labs Voice Avatars API
  slug: wellsaid-voice-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellsaid/openapi/wellsaid-voice-avatars-api-openapi.yml
consequence_counts:
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WellSaid Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'WellSaid Labs exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WellSaid Labs
provider_slug: wellsaid
slug: wellsaid-agentic-access
source_filename: wellsaid-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/wellsaid-clips-api-openapi.yml, openapi/wellsaid-pronunciation-api-openapi.yml,\n  openapi/wellsaid-text-to-speech-api-openapi.yml, openapi/wellsaid-voice-avatars-api-openapi.yml,\n  openapi/wellsaid-voices-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 9\n    connected: 9\n  by_consequence:\n    write: 9\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /tts/clips\n  method: post\n  operationId: createClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tts/clips\n  method: get\n  operationId: listClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/clips/{clip-id}\n  method: get\n  operationId: getClip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/clips/combine\n  method: post\n  operationId: combineClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/respelling-suggestions\n  method: get\n  operationId: getRespellingSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/replacement-libraries\n  method: get\n  operationId: listReplacementLibraries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/replacement-libraries\n  method: post\n  operationId: createReplacementLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/replacement-libraries/{library-id}\n  method: get\n  operationId: getReplacementLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/replacement-libraries/{library-id}\n  method: delete\n  operationId:\
  \ deleteReplacementLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/replacement-libraries/{library-id}/replacements\n  method: get\n  operationId: listReplacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/replacement-libraries/{library-id}/replacements\n  method: post\n  operationId: createReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/replacement-libraries/{library-id}/replacements/{replacement-id}\n\
  \  method: get\n  operationId: getReplacement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/replacement-libraries/{library-id}/replacements/{replacement-id}\n  method: delete\n  operationId: deleteReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/stream\n  method: post\n  operationId: streamTextToSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/clips\n  method: post\n  operationId:\
  \ createClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/word-timing\n  method: post\n  operationId: renderWordTiming\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avatars\n  method: get\n  operationId: listAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/avatars\n  method: get\n  operationId: getAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wellsaid/agentic-access/wellsaid-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Artificial Intelligence
- Text-to-Speech
- Voice
- Audio
---
