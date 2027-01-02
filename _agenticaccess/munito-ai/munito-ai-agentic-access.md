---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 8
api_specs:
- filename: munito-ai-audio-api-openapi.yml
  format: yaml
  label: Munito AI Audio API
  slug: munito-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-audio-api-openapi.yml
- filename: munito-ai-completions-api-openapi.yml
  format: yaml
  label: Munito AI Completions API
  slug: munito-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-completions-api-openapi.yml
- filename: munito-ai-decisions-api-openapi.yml
  format: yaml
  label: Munito AI Decisions API
  slug: munito-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-decisions-api-openapi.yml
- filename: munito-ai-embeddings-api-openapi.yml
  format: yaml
  label: Munito AI Embeddings API
  slug: munito-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-embeddings-api-openapi.yml
- filename: munito-ai-messages-api-openapi.yml
  format: yaml
  label: Munito AI Messages API
  slug: munito-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-messages-api-openapi.yml
- filename: munito-ai-models-api-openapi.yml
  format: yaml
  label: Munito AI Models API
  slug: munito-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-models-api-openapi.yml
- filename: munito-ai-ocr-api-openapi.yml
  format: yaml
  label: Munito AI OCR API
  slug: munito-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-ocr-api-openapi.yml
- filename: munito-ai-responses-api-openapi.yml
  format: yaml
  label: Munito AI Responses API
  slug: munito-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munito-ai/openapi/munito-ai-responses-api-openapi.yml
consequence_counts:
  read: 8
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Munito AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Munito AI exposes 23 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Munito AI
provider_slug: munito-ai
slug: munito-ai-agentic-access
source_filename: munito-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/munito-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 15\n    connected: 8\n  by_consequence:\n    write: 15\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /systemone\n  method: post\n  operationId: createDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decisions\n  method: post\n  operationId: createOpenAIDecision\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watermarking/detect\n  method: post\n  operationId: detectWatermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: get\n  operationId: listChatCompletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions/{completion_id}\n  method: delete\n  operationId: deleteChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions/{completion_id}\n  method: get\n  operationId: getChatCompletion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions/{completion_id}\n  method: post\n  operationId: updateChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions/{completion_id}/messages\n  method: get\n  operationId: listChatCompletionMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/count_tokens\n  method: post\n  operationId: countMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses/{response_id}\n  method: get\n  operationId: getResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses/{response_id}\n  method: delete\n  operationId: deleteResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /responses/{response_id}/input_items\n  method: get\n  operationId: listInputItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses/{response_id}/cancel\n  method: post\n  operationId: cancelResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n\
  \  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocr\n  method: post\n  operationId: createOcr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocr/{request_id}\n  method: get\n  operationId: getOcr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ocr/{request_id}\n  method: delete\n  operationId: cancelOcr\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model}\n  method: get\n  operationId: retrieveModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/munito-ai/agentic-access/munito-ai-agentic-access.yml
summary_line: 23 operations · 15 acting
tags:
- Company
- Artificial Intelligence
- Inference
- Open Source
- GDPR
- LLM
- Sandbox
- Europe
- GPU
- Y Combinator
---
