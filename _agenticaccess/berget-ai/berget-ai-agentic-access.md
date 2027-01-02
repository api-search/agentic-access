---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 4
api_specs:
- filename: berget-ai-audio-api-openapi.yml
  format: yaml
  label: Berget AI Audio API
  slug: berget-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-audio-api-openapi.yml
- filename: berget-ai-embeddings-api-openapi.yml
  format: yaml
  label: Berget AI Embeddings API
  slug: berget-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-embeddings-api-openapi.yml
- filename: berget-ai-models-api-openapi.yml
  format: yaml
  label: Berget AI Models API
  slug: berget-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-models-api-openapi.yml
- filename: berget-ai-ocr-api-openapi.yml
  format: yaml
  label: Berget AI OCR API
  slug: berget-ai-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-ocr-api-openapi.yml
- filename: berget-ai-rerank-api-openapi.yml
  format: yaml
  label: Berget AI Rerank API
  slug: berget-ai-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-rerank-api-openapi.yml
- filename: berget-ai-system-one-api-openapi.yml
  format: yaml
  label: Berget AI System One API
  slug: berget-ai-system-one-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-system-one-api-openapi.yml
- filename: berget-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Berget AI Chat Completions API
  slug: berget-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berget-ai/openapi/berget-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 4
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Berget AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Berget AI exposes 11 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Berget AI
provider_slug: berget-ai
slug: berget-ai-agentic-access
source_filename: berget-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/berget-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 4\n    acting: 7\n  by_consequence:\n    read: 4\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models/\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{*}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings/\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rerank/\n\
  \  method: post\n  operationId: rerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/systemone/\n  method: post\n  operationId: systemOne\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/realtime\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ocr\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ocr/result/{taskId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ocr/pages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/berget-ai/agentic-access/berget-ai-agentic-access.yml
summary_line: 11 operations · 7 acting
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Embeddings
- Speech-to-Text
- OCR
- Sweden
- Data Sovereignty
---
