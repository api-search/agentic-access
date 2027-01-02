---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: qwen-embeddings-api-openapi.yml
  format: yaml
  label: Qwen Embeddings API
  slug: qwen-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-embeddings-api-openapi.yml
- filename: qwen-compatible-mode-api-openapi.yml
  format: yaml
  label: Qwen Compatible Mode API
  slug: qwen-compatible-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-compatible-mode-api-openapi.yml
- filename: qwen-entitlement-api-openapi.yml
  format: yaml
  label: Qwen Entitlement API
  slug: qwen-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-entitlement-api-openapi.yml
- filename: qwen-health-api-openapi.yml
  format: yaml
  label: Qwen Health API
  slug: qwen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-health-api-openapi.yml
- filename: qwen-mcp-api-openapi.yml
  format: yaml
  label: Qwen MCP API
  slug: qwen-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-mcp-api-openapi.yml
- filename: qwen-oss-api-openapi.yml
  format: yaml
  label: Qwen Oss API
  slug: qwen-oss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-oss-api-openapi.yml
- filename: qwen-plugin-auth-api-openapi.yml
  format: yaml
  label: Qwen Plugin Auth API
  slug: qwen-plugin-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-auth-api-openapi.yml
- filename: qwen-plugin-hub-api-openapi.yml
  format: yaml
  label: Qwen Plugin Hub API
  slug: qwen-plugin-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-hub-api-openapi.yml
- filename: qwen-plugin-mcp-api-openapi.yml
  format: yaml
  label: Qwen Plugin Mcp API
  slug: qwen-plugin-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-plugin-mcp-api-openapi.yml
- filename: qwen-protocol-api-openapi.yml
  format: yaml
  label: Qwen Protocol API
  slug: qwen-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-protocol-api-openapi.yml
- filename: qwen-services-api-openapi.yml
  format: yaml
  label: Qwen Services API
  slug: qwen-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-services-api-openapi.yml
- filename: qwen-status-taobao-api-openapi.yml
  format: yaml
  label: Qwen Status.taobao API
  slug: qwen-status-taobao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-status-taobao-api-openapi.yml
- filename: qwen-tasks-api-openapi.yml
  format: yaml
  label: Qwen Tasks API
  slug: qwen-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-tasks-api-openapi.yml
- filename: qwen-chat-completions-api-openapi.yml
  format: yaml
  label: Qwen Chat Completions API
  slug: qwen-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-chat-completions-api-openapi.yml
- filename: qwen-models-api-openapi.yml
  format: yaml
  label: Qwen Models API
  slug: qwen-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qwen/openapi/qwen-models-api-openapi.yml
consequence_counts:
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Qwen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Qwen exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Qwen
provider_slug: qwen
slug: qwen-agentic-access
source_filename: qwen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/qwen-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 2\n    connected: 1\n  by_consequence:\n    write: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  operationId: createEmbeddings\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/qwen/agentic-access/qwen-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Artificial Intelligence
- LLM
- Inference
- Open Source
- Alibaba
- Multi-Modal
- Foundation Models
---
