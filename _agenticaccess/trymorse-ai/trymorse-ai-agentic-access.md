---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: trymorse-ai-audio-api-openapi.yml
  format: yaml
  label: Morse Audio API
  slug: trymorse-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-audio-api-openapi.yml
- filename: trymorse-ai-fetch-api-openapi.yml
  format: yaml
  label: Morse Fetch API
  slug: trymorse-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-fetch-api-openapi.yml
- filename: trymorse-ai-images-api-openapi.yml
  format: yaml
  label: Morse Images API
  slug: trymorse-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-images-api-openapi.yml
- filename: trymorse-ai-messages-api-openapi.yml
  format: yaml
  label: Morse Messages API
  slug: trymorse-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-messages-api-openapi.yml
- filename: trymorse-ai-models-api-openapi.yml
  format: yaml
  label: Morse Models API
  slug: trymorse-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-models-api-openapi.yml
- filename: trymorse-ai-responses-api-openapi.yml
  format: yaml
  label: Morse Responses API
  slug: trymorse-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-responses-api-openapi.yml
- filename: trymorse-ai-search-api-openapi.yml
  format: yaml
  label: Morse Search API
  slug: trymorse-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-search-api-openapi.yml
- filename: trymorse-ai-version-api-openapi.yml
  format: yaml
  label: Morse Version API
  slug: trymorse-ai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-version-api-openapi.yml
- filename: trymorse-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Morse Chat Completions API
  slug: trymorse-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymorse-ai/openapi/trymorse-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Morse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Morse exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Morse
provider_slug: trymorse-ai
slug: trymorse-ai-agentic-access
source_filename: trymorse-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/trymorse-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 5\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{id}\n  method: get\n  operationId: retrieveModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch\n  method: post\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audio/transcriptions\n  method: post\n  operationId: transcribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/version\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trymorse-ai/agentic-access/trymorse-ai-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- Private Inference
- Security
- OpenAI-Compatible
---
