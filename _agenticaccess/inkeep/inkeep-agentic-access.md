---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: inkeep-analytics-api-openapi.yml
  format: yaml
  label: Inkeep Analytics API
  slug: inkeep-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkeep/openapi/inkeep-analytics-api-openapi.yml
- filename: inkeep-challenge-api-openapi.yml
  format: yaml
  label: Inkeep Challenge API
  slug: inkeep-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkeep/openapi/inkeep-challenge-api-openapi.yml
- filename: inkeep-chat-sessions-api-openapi.yml
  format: yaml
  label: Inkeep Chat Sessions API
  slug: inkeep-chat-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkeep/openapi/inkeep-chat-sessions-api-openapi.yml
- filename: inkeep-hello-api-openapi.yml
  format: yaml
  label: Inkeep Hello API
  slug: inkeep-hello-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkeep/openapi/inkeep-hello-api-openapi.yml
- filename: inkeep-chat-completions-api-openapi.yml
  format: yaml
  label: Inkeep Chat Completions API
  slug: inkeep-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkeep/openapi/inkeep-chat-completions-api-openapi.yml
consequence_counts:
  read: 3
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inkeep Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Inkeep exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inkeep
provider_slug: inkeep
slug: inkeep-agentic-access
source_filename: inkeep-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/inkeep-analytics-api-openapi.yml, openapi/inkeep-challenge-api-openapi.yml,\n  openapi/inkeep-chat-completions-api-openapi.yml, openapi/inkeep-chat-sessions-api-openapi.yml,\n  openapi/inkeep-hello-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 6\n    connected: 3\n  by_consequence:\n    write: 6\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /conversations\n  method: post\n  operationId: createConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: createFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: post\n  operationId: logEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/challenge\n  method:\
  \ get\n  operationId: challenge_v1_challenge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/chat_sessions/chat_results\n  method: post\n  operationId: createChatSessionAndChatResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/chat_sessions/{chat_session_id}/chat_results\n  method:\
  \ post\n  operationId: continueChatSessionAndChatResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hello\n  method: get\n  operationId: get_hello_v1_hello_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inkeep/agentic-access/inkeep-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Artificial Intelligence
- Support
- RAG
- Agents
- Documentation
- Real-Time
---
