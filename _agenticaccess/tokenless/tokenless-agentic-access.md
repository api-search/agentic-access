---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: tokenless-anthropic-api-openapi.yml
  format: yaml
  label: Tokenless Anthropic API
  slug: tokenless-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-anthropic-api-openapi.yml
- filename: tokenless-byok-api-openapi.yml
  format: yaml
  label: Tokenless BYOK API
  slug: tokenless-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-byok-api-openapi.yml
- filename: tokenless-openai-api-openapi.yml
  format: yaml
  label: Tokenless Open AI API
  slug: tokenless-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-openai-api-openapi.yml
- filename: tokenless-usage-api-openapi.yml
  format: yaml
  label: Tokenless Usage API
  slug: tokenless-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenless/openapi/tokenless-usage-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tokenless Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/provider-keys/{provider}
operation_count: 15
overview: 'Tokenless exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tokenless
provider_slug: tokenless
slug: tokenless-agentic-access
source_filename: tokenless-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tokenless-compatibility-openapi.yml, openapi/tokenless-usage-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 7\n    connected: 8\n  by_consequence:\n    write: 6\n    read: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /openai/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openai/v1/responses\n\
  \  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openai/v1/models\n  method: get\n  operationId: listOpenAIModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /anthropic/v1/messages\n  method: post\n  operationId: createMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/v1/models\n  method: get\n  operationId: listAnthropicModels\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provider-keys\n  method: get\n  operationId: listProviderKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provider-keys/{provider}\n  method: put\n  operationId: setProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provider-keys/{provider}\n  method: patch\n  operationId: updateProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/provider-keys/{provider}\n  method: delete\n  operationId: revokeProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/requests\n  method: get\n  operationId: listUsageRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/requests/{request_id}\n  method: get\n  operationId: getUsageRequest\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/requests/{request_id}/feedback\n  method: post\n  operationId: setUsageFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage/sessions\n  method: get\n  operationId: getUsageSessionSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/sessions/list\n  method: get\n  operationId: listUsageSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tokenless/agentic-access/tokenless-agentic-access.yml
summary_line: 15 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- LLM Routing
- OpenAI-Compatible
- Anthropic Compatible
- Reinforcement Learning
- Evaluation
- Developer Tools
---
