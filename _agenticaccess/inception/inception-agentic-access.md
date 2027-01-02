---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: inception-edit-api-openapi.yml
  format: yaml
  label: Inception Edit API
  slug: inception-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-edit-api-openapi.yml
- filename: inception-fim-api-openapi.yml
  format: yaml
  label: Inception FIM API
  slug: inception-fim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-fim-api-openapi.yml
- filename: inception-models-api-openapi.yml
  format: yaml
  label: Inception Models API
  slug: inception-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-models-api-openapi.yml
- filename: inception-decisions-api-openapi.yml
  format: yaml
  label: Inception Decisions API
  slug: inception-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-decisions-api-openapi.yml
- filename: inception-chat-completions-api-openapi.yml
  format: yaml
  label: Inception Chat Completions API
  slug: inception-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inception/openapi/inception-chat-completions-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inception Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Inception exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inception
provider_slug: inception
slug: inception-agentic-access
source_filename: inception-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-19'\nmethod: generated\nsource: openapi/inception-openapi-original.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fim/completions\n  method: post\n  operationId: createFimCompletion\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/edit/completions\n  method: post\n  operationId: createEditCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions/models\n  method: get\n  operationId: listChatModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fim/completions/models\n  method: get\n  operationId: listFIMModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/edit/completions/models\n  method: get\n  operationId: listEditModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inception/agentic-access/inception-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- LLM
- Diffusion Models
- Code Completion
- Machine Learning
- Developer Tools
- Foundation Models
---
