---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: vercel-webhooks-asyncapi.yml
  format: yaml
  label: Vercel Webhooks
  slug: vercel-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/vercel/refs/heads/main/asyncapi/vercel-webhooks-asyncapi.yml
- filename: vercel-chats-api-openapi.yml
  format: yaml
  label: Vercel Chats API
  slug: vercel-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chats-api-openapi.yml
- filename: vercel-embeddings-api-openapi.yml
  format: yaml
  label: Vercel Embeddings API
  slug: vercel-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-embeddings-api-openapi.yml
- filename: vercel-models-api-openapi.yml
  format: yaml
  label: Vercel Models API
  slug: vercel-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-models-api-openapi.yml
- filename: vercel-perimeters-api-openapi.yml
  format: yaml
  label: Vercel Perimeters API
  slug: vercel-perimeters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-perimeters-api-openapi.yml
- filename: vercel-chat-completions-api-openapi.yml
  format: yaml
  label: Vercel Chat Completions API
  slug: vercel-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vercel/openapi/vercel-chat-completions-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vercel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Vercel exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vercel
provider_slug: vercel
slug: vercel-agentic-access
source_filename: vercel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/vercel-ai-gateway-openapi.yml, openapi/vercel-v0-platform-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: post\n  operationId: createChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/{chatId}\n  method: post\n  operationId: continueChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/{chatId}\n  method: get\n  operationId: getChat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vercel/agentic-access/vercel-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- AI Gateway
- Gateways
- Observability
- Webhook
- Serverless
- Hosting
- Deployment
---
