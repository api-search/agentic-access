---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
api_specs:
- filename: allmcps-a2a-api-openapi.yml
  format: yaml
  label: AllMCPs A2a API
  slug: allmcps-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-a2a-api-openapi.yml
- filename: allmcps-acp-api-openapi.yml
  format: yaml
  label: AllMCPs Acp API
  slug: allmcps-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-acp-api-openapi.yml
- filename: allmcps-ads-api-openapi.yml
  format: yaml
  label: AllMCPs Ads API
  slug: allmcps-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-ads-api-openapi.yml
- filename: allmcps-agent-api-openapi.yml
  format: yaml
  label: AllMCPs Agent API
  slug: allmcps-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-agent-api-openapi.yml
- filename: allmcps-badge-api-openapi.yml
  format: yaml
  label: AllMCPs Badge API
  slug: allmcps-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-badge-api-openapi.yml
- filename: allmcps-boost-api-openapi.yml
  format: yaml
  label: AllMCPs Boost API
  slug: allmcps-boost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-boost-api-openapi.yml
- filename: allmcps-categories-api-openapi.yml
  format: yaml
  label: AllMCPs Categories API
  slug: allmcps-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-categories-api-openapi.yml
- filename: allmcps-health-api-openapi.yml
  format: yaml
  label: AllMCPs Health API
  slug: allmcps-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-health-api-openapi.yml
- filename: allmcps-mcp-api-openapi.yml
  format: yaml
  label: AllMCPs MCP API
  slug: allmcps-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-mcp-api-openapi.yml
- filename: allmcps-search-api-openapi.yml
  format: yaml
  label: AllMCPs Search API
  slug: allmcps-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-search-api-openapi.yml
- filename: allmcps-servers-api-openapi.yml
  format: yaml
  label: AllMCPs Servers API
  slug: allmcps-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-servers-api-openapi.yml
- filename: allmcps-submit-api-openapi.yml
  format: yaml
  label: AllMCPs Submit API
  slug: allmcps-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allmcps/openapi/allmcps-submit-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AllMCPs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/agent/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/acp/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/boost/checkout
operation_count: 17
overview: 'AllMCPs exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 7 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AllMCPs
provider_slug: allmcps
slug: allmcps-agentic-access
source_filename: allmcps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/allmcps-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 7\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}\n  method: get\n  operationId: getServerById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp/{id}/markdown\n  method: get\n  operationId: getServerMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/submit\n  method: post\n  operationId: submitServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/agent/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/register/confirm\n  method: post\n  operationId: confirmAgentRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/claim\n  method: post\n  operationId: claimListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:claim\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/revoke\n  method: post\n  operationId: revokeAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/boost/pricing\n  method: get\n  operationId: getBoostPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/boost/checkout\n  method: post\n  operationId: createBoostCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/boost/x402\n  method: post\n  operationId: buyBoostX402\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ads/x402\n  method: post\n  operationId: buyAdX402\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a\n  method: post\n  operationId: a2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/acp/checkout_sessions\n  method: post\n  operationId: acpCreateCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - checkout:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/badge/{id}\n  method: get\n  operationId: getBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/allmcps/agentic-access/allmcps-agentic-access.yml
summary_line: 17 operations · 10 acting · 1 human-in-the-loop
tags:
- Directory
- MCP
- AI Agents
- Developer Tools
- Search & Data Extraction
- Finance & Fintech
- Communications
- Knowledge & Memory
---
