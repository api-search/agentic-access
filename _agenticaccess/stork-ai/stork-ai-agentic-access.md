---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: stork-ai-live-avatars-api-openapi.yml
  format: yaml
  label: Stork.AI Live Avatars API
  slug: stork-ai-live-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-live-avatars-api-openapi.yml
- filename: stork-ai-singing-video-api-openapi.yml
  format: yaml
  label: Stork.AI Singing Video API
  slug: stork-ai-singing-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-singing-video-api-openapi.yml
- filename: stork-ai-speech-api-openapi.yml
  format: yaml
  label: Stork.AI Speech API
  slug: stork-ai-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-speech-api-openapi.yml
- filename: stork-ai-talking-photo-api-openapi.yml
  format: yaml
  label: Stork.AI Talking Photo API
  slug: stork-ai-talking-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-talking-photo-api-openapi.yml
- filename: stork-ai-uploads-api-openapi.yml
  format: yaml
  label: Stork.AI Uploads API
  slug: stork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-uploads-api-openapi.yml
- filename: stork-ai-voices-api-openapi.yml
  format: yaml
  label: Stork.AI Voices API
  slug: stork-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-voices-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stork.AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/live-avatars
operation_count: 14
overview: 'Stork.AI exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stork.AI
provider_slug: stork-ai
slug: stork-ai-agentic-access
source_filename: stork-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/stork-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 6\n    connected: 8\n  by_consequence:\n    write: 5\n    read: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/talking-photo\n  method: post\n  operationId: createTalkingPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/talking-photo\n  method: get\n  operationId: getTalkingPhoto\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/talking-photo/estimate\n  method: post\n  operationId: estimateTalkingPhoto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/speech\n  method: get\n  operationId: getSpeech\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/speech/estimate\n  method: post\n  operationId: estimateSpeech\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/singing-video\n  method: post\n  operationId: createSingingVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/singing-video\n  method: get\n  operationId: getSingingVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/singing-video/estimate\n  method: post\n  operationId: estimateSingingVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live-avatars\n  method: post\n  operationId: createLiveAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/live-avatars\n  method: get\n  operationId: getLiveAvatar\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live-avatars/replace\n  method: post\n  operationId: replaceLiveAvatarPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stork-ai/agentic-access/stork-ai-agentic-access.yml
summary_line: 14 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Video Generation
- Text-to-Speech
- Talking Avatars
- MCP
- Web Search
- Developer Tools
---
