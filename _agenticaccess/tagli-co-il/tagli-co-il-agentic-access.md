---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: tagli-co-il-catalog-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Catalog API
  slug: tagli-co-il-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-catalog-api-openapi.yml
- filename: tagli-co-il-discovery-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Discovery API
  slug: tagli-co-il-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-discovery-api-openapi.yml
- filename: tagli-co-il-search-api-openapi.yml
  format: yaml
  label: TAGLI Semantic Commerce Search API
  slug: tagli-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-search-api-openapi.yml
- filename: tagli-co-il-ucp-api-openapi.yml
  format: yaml
  label: TAGLI Universal Commerce Protocol (UCP) API
  slug: tagli-co-il-ucp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-ucp-api-openapi.yml
- filename: tagli-co-il-mcp-api-openapi.yml
  format: yaml
  label: TAGLI MCP Server API
  slug: tagli-co-il-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-mcp-api-openapi.yml
- filename: tagli-co-il-quotes-api-openapi.yml
  format: yaml
  label: TAGLI Agentic Commerce Quotes API
  slug: tagli-co-il-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-quotes-api-openapi.yml
- filename: tagli-co-il-kg-api-openapi.yml
  format: yaml
  label: TAGLI Knowledge Graph API
  slug: tagli-co-il-kg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-kg-api-openapi.yml
- filename: tagli-co-il-pdf-api-openapi.yml
  format: yaml
  label: TAGLI Quote PDF API
  slug: tagli-co-il-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-pdf-api-openapi.yml
- filename: tagli-co-il-restricted-hold-api-openapi.yml
  format: yaml
  label: TAGLI Restricted HOLD API
  slug: tagli-co-il-restricted-hold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagli-co-il/openapi/tagli-co-il-restricted-hold-api-openapi.yml
consequence_counts:
  physical: 2
  read: 11
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TAGLI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /wp-json/tagli/v1/mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wp-json/tagli/v1/agent/order-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wp-json/tagli/v1/human/approve
operation_count: 20
overview: 'TAGLI exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 6 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TAGLI
provider_slug: tagli-co-il
slug: tagli-co-il-agentic-access
source_filename: tagli-co-il-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/tagli-co-il-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 11\n    acting: 9\n  by_consequence:\n    read: 11\n    write: 6\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /machine-search.json\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products.json\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /tagli-capabilities.json\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tagli-data.json\n  method: get\n  operationId: getIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/kg\n  method: get\n  operationId: getKnowledgeGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/mcp-manifest\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/mcp-status\n  method: get\n  operationId: getMcpStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/mcp\n  method: get\n  operationId: getMcpServerMethodNotAllowed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/mcp\n  method: post\n  operationId: callMcpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/mcp\n  method: delete\n  operationId: deleteMcpSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /wp-json/tagli/v1/agent/handshake\n  method: post\n  operationId: agentHandshake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/agent/estimate\n  method: post\n  operationId: agentEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/agent/quote\n  method: post\n  operationId: agentQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/agent/status\n  method: get\n  operationId: getAgentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/agent/status\n  method: post\n  operationId: postAgentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/public-quote/{quote_id}/pdf\n  method: get\n  operationId: getPublicQuotePdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/tagli/v1/agent/order-intent\n  method: post\n  operationId:\
  \ agentOrderIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/human/request-otp\n  method: post\n  operationId: humanRequestOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/human/approve\n  method: post\n  operationId: humanApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/tagli/v1/human/reject\n  method: post\n  operationId: humanReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tagli-co-il/agentic-access/tagli-co-il-agentic-access.yml
summary_line: 20 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- E-Commerce
- Promotional Products
- Israel
- B2B
- Manufacturing
- MCP
- Universal Commerce Protocol
- Agentic Commerce
---
