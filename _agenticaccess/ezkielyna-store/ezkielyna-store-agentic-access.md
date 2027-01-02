---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: ezkielyna-store-images-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Images API
  slug: ezkielyna-store-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-images-api-openapi.yml
- filename: ezkielyna-store-messages-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Messages API
  slug: ezkielyna-store-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-messages-api-openapi.yml
- filename: ezkielyna-store-models-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Models API
  slug: ezkielyna-store-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-models-api-openapi.yml
- filename: ezkielyna-store-responses-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Responses API
  slug: ezkielyna-store-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-responses-api-openapi.yml
- filename: ezkielyna-store-chat-completions-api-openapi.yml
  format: yaml
  label: Ezkielyna Free Models Chat Completions API
  slug: ezkielyna-store-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezkielyna-store/openapi/ezkielyna-store-chat-completions-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ezkielyna Free Models Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Ezkielyna Free Models exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ezkielyna Free Models
provider_slug: ezkielyna-store
slug: ezkielyna-store-agentic-access
source_filename: ezkielyna-store-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/ezkielyna-store-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 1\n    acting: 4\n  by_consequence:\n    read: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ezkielyna-store/agentic-access/ezkielyna-store-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- API credit
- AI models
- Digital products
- VPS
- QRIS payment
---
