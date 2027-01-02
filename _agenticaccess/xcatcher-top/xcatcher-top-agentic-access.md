---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: xcatcher-top-authentication-api-openapi.yml
  format: yaml
  label: Xcatcher Authentication API
  slug: xcatcher-top-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-authentication-api-openapi.yml
- filename: xcatcher-top-compatibility-payments-api-openapi.yml
  format: yaml
  label: Xcatcher Compatibility payments API
  slug: xcatcher-top-compatibility-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-compatibility-payments-api-openapi.yml
- filename: xcatcher-top-direct-x402-api-openapi.yml
  format: yaml
  label: Xcatcher Direct x402 API
  slug: xcatcher-top-direct-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-direct-x402-api-openapi.yml
- filename: xcatcher-top-discovery-api-openapi.yml
  format: yaml
  label: Xcatcher Discovery API
  slug: xcatcher-top-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-discovery-api-openapi.yml
- filename: xcatcher-top-keys-api-openapi.yml
  format: yaml
  label: Xcatcher Keys API
  slug: xcatcher-top-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-keys-api-openapi.yml
- filename: xcatcher-top-mcp-api-openapi.yml
  format: yaml
  label: Xcatcher MCP API
  slug: xcatcher-top-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-mcp-api-openapi.yml
- filename: xcatcher-top-tasks-api-openapi.yml
  format: yaml
  label: Xcatcher Tasks API
  slug: xcatcher-top-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcatcher-top/openapi/xcatcher-top-tasks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 12
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Xcatcher Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tasks/{task_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/x402/crawl
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/x402/topup
operation_count: 22
overview: 'Xcatcher exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 6 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Xcatcher
provider_slug: xcatcher-top
slug: xcatcher-top-agentic-access
source_filename: xcatcher-top-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xcatcher-top-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 12\n    acting: 10\n  by_consequence:\n    read: 12\n    write: 6\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /mcp/health\n  method: get\n  operationId: getMcpHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/preflight\n  method: post\n  operationId: preflightCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/demo\n  method: get\n  operationId: getSampleResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/crawl\n  method: post\n  operationId: directX402Crawl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/tasks/{task_id}\n  method: get\n  operationId: getDirectTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/tasks/{task_id}/results\n  method: get\n  operationId: getDirectResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/tasks/{task_id}/download\n  method: get\n  operationId: downloadDirectResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{key_id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/results\n  method: get\n  operationId: getTaskResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/download\n  method: get\n  operationId: downloadTaskResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tasks/{task_id}/cancel\n  method: post\n  operationId: cancelTask\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/x402/quote\n  method: get\n  operationId: createPointsQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/x402/topup\n  method: post\n  operationId: topUpAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xcatcher-top/agentic-access/xcatcher-top-agentic-access.yml
summary_line: 22 operations · 10 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Data
- Monitoring
- X
- MCP
---
