---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: actionpower-nlp-api-openapi.yml
  format: yaml
  label: Actionpower NLP API
  slug: actionpower-nlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-nlp-api-openapi.yml
- filename: actionpower-stt-api-openapi.yml
  format: yaml
  label: Actionpower STT API
  slug: actionpower-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-stt-api-openapi.yml
- filename: actionpower-tts-api-openapi.yml
  format: yaml
  label: Actionpower TTS API
  slug: actionpower-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-tts-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Actionpower Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /stt/v1/async/transcripts
operation_count: 8
overview: 'Actionpower exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Actionpower
provider_slug: actionpower
slug: actionpower-agentic-access
source_filename: actionpower-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/actionpower-nlp-api-openapi.yml, openapi/actionpower-stt-api-openapi.yml, openapi/actionpower-tts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 4\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /nlp/v1/async/minutes\n  method: post\n  operationId: post-nlp-v1-async-minutes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /nlp/v1/async/minutes/{rid}\n  method: get\n  operationId: get-nlp-v1-async-minutes-rid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nlp/v1/sync/paragraphs\n  method: post\n  operationId: post-nlp-v1-sync-paragraphs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/v1/sync/transcripts\n  method: post\n  operationId: post-stt-v1-sync-transcripts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/v1/async/transcripts\n\
  \  method: post\n  operationId: post-stt-v1-async-transcripts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/v1/async/transcripts/{rid}\n  method: get\n  operationId: get-stt-v1-async-transctips-rid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stt/v1/async/transcripts/{rid}/{format}\n  method: get\n  operationId: get-stt-v1-async-transctips-rid-format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/v1/sync/audios\n  method: post\n  operationId: post-tts-v1-sync-audios\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/actionpower/agentic-access/actionpower-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Speech Recognition
- Speech-to-Text
- Text-to-Speech
- Natural Language Processing
- Artificial Intelligence
- Transcription
- Voice
- Meeting Intelligence
- gRPC
- South Korea
---
