---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: prowl-chat-keys-api-openapi.yml
  format: yaml
  label: Prowl Keys API
  slug: prowl-chat-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-keys-api-openapi.yml
- filename: prowl-chat-tools-api-openapi.yml
  format: yaml
  label: Prowl Tools API
  slug: prowl-chat-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-tools-api-openapi.yml
- filename: prowl-chat-usage-api-openapi.yml
  format: yaml
  label: Prowl Usage API
  slug: prowl-chat-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-usage-api-openapi.yml
- filename: prowl-chat-wallet-api-openapi.yml
  format: yaml
  label: Prowl Wallet API
  slug: prowl-chat-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-wallet-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Prowl Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{key_id}
operation_count: 10
overview: 'Prowl exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prowl
provider_slug: prowl-chat
slug: prowl-chat-agentic-access
source_filename: prowl-chat-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/prowl-chat-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/wallet\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/wallet/invocations\n  method: get\n  operationId: getWalletInvocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/usage/tools\n  method: get\n  operationId: getUsageTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage/summary\n  method: get\n  operationId: getUsageSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/pricing\n  method: get\n  operationId: getToolsPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/catalog\n  method: get\n  operationId: getToolsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/health\n  method: get\n  operationId: getToolsHealth\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys\n  method: get\n  operationId: getKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys/{key_id}\n  method: delete\n  operationId: revokeKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/prowl-chat/agentic-access/prowl-chat-agentic-access.yml
summary_line: 10 operations · 2 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Market Data
- MCP
- Real-World
---
