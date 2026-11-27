---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: flowspeech-quota-api-openapi.yml
  format: yaml
  label: FlowSpeech Quota API
  slug: flowspeech-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-quota-api-openapi.yml
- filename: flowspeech-tts-api-openapi.yml
  format: yaml
  label: FlowSpeech Tts API
  slug: flowspeech-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-tts-api-openapi.yml
- filename: flowspeech-voices-api-openapi.yml
  format: yaml
  label: FlowSpeech Voices API
  slug: flowspeech-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowspeech/openapi/flowspeech-voices-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FlowSpeech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'FlowSpeech exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FlowSpeech
provider_slug: flowspeech
slug: flowspeech-agentic-access
source_filename: flowspeech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/flowspeech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 2\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tts/jobs\n  method: post\n  operationId: createSpeechJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tts/jobs\n  method: get\n  operationId: findSpeechJob\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tts/jobs/{id}\n  method: get\n  operationId: getSpeechJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tts/jobs/{id}/cancel\n  method: post\n  operationId: cancelSpeechJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quota\n  method: get\n  operationId: getQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flowspeech/agentic-access/flowspeech-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Text-to-Speech
- Artificial Intelligence
- Voice
- Asynchronous
---
