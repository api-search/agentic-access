---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: voracompute-com-chat-completions-api-openapi.yml
  format: yaml
  label: Vora Compute Chat Completions API
  slug: voracompute-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-chat-completions-api-openapi.yml
- filename: voracompute-com-messages-api-openapi.yml
  format: yaml
  label: Vora Compute Messages API
  slug: voracompute-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-messages-api-openapi.yml
- filename: voracompute-com-models-api-openapi.yml
  format: yaml
  label: Vora Compute Models API
  slug: voracompute-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-models-api-openapi.yml
- filename: voracompute-com-responses-api-openapi.yml
  format: yaml
  label: Vora Compute Responses API
  slug: voracompute-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-responses-api-openapi.yml
- filename: voracompute-com-usage-api-openapi.yml
  format: yaml
  label: Vora Compute Usage API
  slug: voracompute-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voracompute-com/openapi/voracompute-com-usage-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vora Compute Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Vora Compute exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vora Compute
provider_slug: voracompute-com
slug: voracompute-com-agentic-access
source_filename: voracompute-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/voracompute-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: createAnthropicMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: countAnthropicMessageTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/voracompute-com/agentic-access/voracompute-com-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Artificial Intelligence
- Inference
- Open-Weight Models
- OpenAI-Compatible
- Anthropic Compatible
- European Union
- Data Residency
- Company
---
