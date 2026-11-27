---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: featherless-completions-api-openapi.yml
  format: yaml
  label: Featherless AI Completions API
  slug: featherless-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featherless/openapi/featherless-completions-api-openapi.yml
- filename: featherless-embeddings-api-openapi.yml
  format: yaml
  label: Featherless AI Embeddings API
  slug: featherless-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featherless/openapi/featherless-embeddings-api-openapi.yml
- filename: featherless-models-api-openapi.yml
  format: yaml
  label: Featherless AI Models API
  slug: featherless-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featherless/openapi/featherless-models-api-openapi.yml
- filename: featherless-account-api-openapi.yml
  format: yaml
  label: Featherless AI Account API
  slug: featherless-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featherless/openapi/featherless-account-api-openapi.yml
- filename: featherless-chat-completions-api-openapi.yml
  format: yaml
  label: Featherless AI Chat Completions API
  slug: featherless-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featherless/openapi/featherless-chat-completions-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Featherless AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Featherless AI exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Featherless AI
provider_slug: featherless
slug: featherless-agentic-access
source_filename: featherless-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/featherless-account-api-openapi.yml, openapi/featherless-chat-completions-api-openapi.yml,\n  openapi/featherless-completions-api-openapi.yml, openapi/featherless-embeddings-api-openapi.yml,\n  openapi/featherless-models-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 2\n    acting: 3\n  by_consequence:\n    read: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /plan\n  method: get\n  operationId: getPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  operationId:\
  \ createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /completions\n  method: post\n  operationId: createCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/featherless/agentic-access/featherless-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Artificial Intelligence
- LLM
- Inference
- Serverless
- Open Models
- Real-Time
---
