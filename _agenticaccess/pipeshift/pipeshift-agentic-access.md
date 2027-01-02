---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: pipeshift-audio-api-openapi.yml
  format: yaml
  label: Pipeshift Audio API
  slug: pipeshift-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-audio-api-openapi.yml
- filename: pipeshift-chat-api-openapi.yml
  format: yaml
  label: Pipeshift Chat API
  slug: pipeshift-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-chat-api-openapi.yml
- filename: pipeshift-embedding-generation-api-openapi.yml
  format: yaml
  label: Pipeshift Embedding Generation API
  slug: pipeshift-embedding-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-embedding-generation-api-openapi.yml
- filename: pipeshift-fastapi-api-openapi.yml
  format: yaml
  label: Pipeshift Fast API
  slug: pipeshift-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-fastapi-api-openapi.yml
- filename: pipeshift-pipeshift-inference-api-api-openapi.yml
  format: yaml
  label: Pipeshift Pipeshift Inference API
  slug: pipeshift-pipeshift-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipeshift/openapi/pipeshift-pipeshift-inference-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pipeshift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/org/{org_id}/deployment/{deployment_id}/chat/completions
operation_count: 9
overview: 'Pipeshift exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pipeshift
provider_slug: pipeshift
slug: pipeshift-agentic-access
source_filename: pipeshift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pipeshift-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 7\n    connected: 2\n  by_consequence:\n    write: 6\n    read: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v0/audio/transcriptions\n  method: post\n  operationId: audio_transcription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/chat/completions\n  method: post\n  operationId: chat_completion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/health/{model}\n  method: get\n  operationId: deployment_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/org/{org_id}/deployment/{deployment_id}/chat/completions\n  method: post\n  operationId: chat_completions_by_deployment_api_v0_org__org_id__deployment__deployment_id__chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v0/embeddings\n  method: post\n  operationId: embedding_gen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/rerank\n  method: post\n  operationId: rerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/embeddings/audio\n  method: post\n  operationId: embedding_audio_gen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/embeddings/audio/raw\n  method: post\n  operationId: embedding_audio_gen_raw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pipeshift/agentic-access/pipeshift-agentic-access.yml
summary_line: 9 operations · 7 acting
tags:
- Inference
- Artificial Intelligence
- LLM
- Machine Learning
- Model Deployment
- Speech-to-Text
- Embeddings
- Company
---
