---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: keyframe-labs-llm-models-api-openapi.yml
  format: yaml
  label: Keyframe Labs LLM models API
  slug: keyframe-labs-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-llm-models-api-openapi.yml
- filename: keyframe-labs-meet-bots-api-openapi.yml
  format: yaml
  label: Keyframe Labs Meet bots API
  slug: keyframe-labs-meet-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-meet-bots-api-openapi.yml
- filename: keyframe-labs-sessions-api-openapi.yml
  format: yaml
  label: Keyframe Labs Sessions API
  slug: keyframe-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-sessions-api-openapi.yml
- filename: keyframe-labs-voices-api-openapi.yml
  format: yaml
  label: Keyframe Labs Voices API
  slug: keyframe-labs-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-voices-api-openapi.yml
- filename: keyframe-labs-avatars-api-openapi.yml
  format: yaml
  label: Keyframe Labs Avatars API
  slug: keyframe-labs-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-avatars-api-openapi.yml
- filename: keyframe-labs-generations-api-openapi.yml
  format: yaml
  label: Keyframe Labs Generations API
  slug: keyframe-labs-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyframe-labs/openapi/keyframe-labs-generations-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Keyframe Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /meet-bot/{bot_id}
operation_count: 13
overview: 'Keyframe Labs exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Keyframe Labs
provider_slug: keyframe-labs
slug: keyframe-labs-agentic-access
source_filename: keyframe-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/keyframe-labs-avatars-api-openapi.yml, openapi/keyframe-labs-generations-api-openapi.yml,\n  openapi/keyframe-labs-llm-models-api-openapi.yml, openapi/keyframe-labs-meet-bots-api-openapi.yml,\n  openapi/keyframe-labs-sessions-api-openapi.yml, openapi/keyframe-labs-voices-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /avatars\n  method: get\n  operationId: listAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations\n  method: post\n  operationId: createGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations\n  method: get\n  operationId: listGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generations/{generation_id}\n  method: get\n  operationId: getGeneration\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm-models\n  method: get\n  operationId: listLlmModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm-models/{model_id}\n  method: get\n  operationId: getLlmModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meet-bot\n  method: post\n  operationId: createMeetBot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meet-bot/{bot_id}\n  method: get\n  operationId: getMeetBotStatus\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meet-bot/{bot_id}\n  method: delete\n  operationId: stopMeetBot\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voices/{voice_id}\n  method: get\n  operationId: getVoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/keyframe-labs/agentic-access/keyframe-labs-agentic-access.yml
summary_line: 13 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Avatars
- Video
- Conversational AI
- Agents
- Real-Time
- Personas
- Voice
- Y Combinator
---
