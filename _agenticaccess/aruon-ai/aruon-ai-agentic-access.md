---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: aruon-ai-coverage-api-openapi.yml
  format: yaml
  label: Aruon AI Coverage API
  slug: aruon-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-coverage-api-openapi.yml
- filename: aruon-ai-hub-api-openapi.yml
  format: yaml
  label: Aruon AI Hub API
  slug: aruon-ai-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-hub-api-openapi.yml
- filename: aruon-ai-mcp-api-openapi.yml
  format: yaml
  label: Aruon AI MCP API
  slug: aruon-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-mcp-api-openapi.yml
- filename: aruon-ai-platform-coverage-json-api-openapi.yml
  format: yaml
  label: Aruon AI Platform Coverage.json API
  slug: aruon-ai-platform-coverage-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-platform-coverage-json-api-openapi.yml
- filename: aruon-ai-well-known-api-openapi.yml
  format: yaml
  label: Aruon AI .well Known API
  slug: aruon-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-well-known-api-openapi.yml
- filename: aruon-ai-pricing-json-api-openapi.yml
  format: yaml
  label: Aruon AI Pricing.json API
  slug: aruon-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-pricing-json-api-openapi.yml
consequence_counts:
  physical: 4
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aruon AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/hub/crypto/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/hub/crypto/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/hub/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 13
overview: 'Aruon AI exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aruon AI
provider_slug: aruon-ai
slug: aruon-ai-agentic-access
source_filename: aruon-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/aruon-ai-beacon-openapi.yml, openapi/aruon-ai-research-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 5\n    connected: 8\n  by_consequence:\n    physical: 4\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing.json\n\
  \  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform-coverage.json\n  method: get\n  operationId: getPlatformCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/server-card\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing.json\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/coverage/band\n  method: get\n  operationId: checkCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hub/order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hub/order/{token}\n  method: get\n  operationId: getOrderStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hub/crypto/start\n  method: post\n  operationId: startCryptoPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hub/crypto/confirm\n  method: post\n  operationId: confirmCryptoPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hub/crypto/quote\n  method: post\n\
  \  operationId: requestNewQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aruon-ai/agentic-access/aruon-ai-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- MCP
- AI Agents
- Small Business
- AI Receptionist
- Security
- Real Estate Research
- Agentic Commerce
---
