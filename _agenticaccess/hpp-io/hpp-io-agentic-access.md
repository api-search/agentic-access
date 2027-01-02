---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: hpp-io-audit-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Audit API
  slug: hpp-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-audit-api-openapi.yml
- filename: hpp-io-images-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Images API
  slug: hpp-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-images-api-openapi.yml
- filename: hpp-io-limits-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Limits API
  slug: hpp-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-limits-api-openapi.yml
- filename: hpp-io-llm-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Llm API
  slug: hpp-io-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-llm-api-openapi.yml
- filename: hpp-io-logs-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Logs API
  slug: hpp-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-logs-api-openapi.yml
- filename: hpp-io-quota-check-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Quota Check API
  slug: hpp-io-quota-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-quota-check-api-openapi.yml
- filename: hpp-io-usage-api-openapi.yml
  format: yaml
  label: HPP (House Party Protocol) Usage API
  slug: hpp-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hpp-io/openapi/hpp-io-usage-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HPP (House Party Protocol) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'HPP (House Party Protocol) exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HPP (House Party Protocol)
provider_slug: hpp-io
slug: hpp-io-agentic-access
source_filename: hpp-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/hpp-io-router-consumer-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 2\n    connected: 6\n  by_consequence:\n    write: 2\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /llm/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images/generations\n  method: post\n  operationId: createImageGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/limits\n  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quota-check\n  method: get\n  operationId: checkQuota\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit\n  method: get\n  operationId: listAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/logs/{logId}/verify\n  method: get\n  operationId: verifyAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hpp-io/agentic-access/hpp-io-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Blockchain
- Layer 2
- Payments
- x402
- MCP
- Agents
- Account Abstraction
---
