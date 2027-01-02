---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: prisminference-com-anthropic-api-openapi.yml
  format: yaml
  label: Prism Anthropic API
  slug: prisminference-com-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-anthropic-api-openapi.yml
- filename: prisminference-com-health-api-openapi.yml
  format: yaml
  label: Prism Health API
  slug: prisminference-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-health-api-openapi.yml
- filename: prisminference-com-models-api-openapi.yml
  format: yaml
  label: Prism Models API
  slug: prisminference-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-models-api-openapi.yml
- filename: prisminference-com-openai-api-openapi.yml
  format: yaml
  label: Prism Open AI API
  slug: prisminference-com-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-openai-api-openapi.yml
- filename: prisminference-com-prism-inference-api-api-openapi.yml
  format: yaml
  label: Prism Prism Inference API
  slug: prisminference-com-prism-inference-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisminference-com/openapi/prisminference-com-prism-inference-api-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prism Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Prism exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prism
provider_slug: prisminference-com
slug: prisminference-com-agentic-access
source_filename: prisminference-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/prisminference-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 6\n    acting: 4\n  by_consequence:\n    read: 6\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model}\n  method: get\n  operationId: retrieveModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: countMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModelsOpenAI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/models/{model}\n  method: get\n  operationId: retrieveModelOpenAI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prisminference-com/agentic-access/prisminference-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Open-Weight Models
- OpenAI-Compatible
- Anthropic Compatible
- Coding Agents
- Zero Data Retention
---
