---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: edgesim-io-acp-api-openapi.yml
  format: yaml
  label: EDGeSIM Acp API
  slug: edgesim-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-acp-api-openapi.yml
- filename: edgesim-io-coverage-api-openapi.yml
  format: yaml
  label: EDGeSIM Coverage API
  slug: edgesim-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-coverage-api-openapi.yml
- filename: edgesim-io-mcp-api-openapi.yml
  format: yaml
  label: EDGeSIM MCP API
  slug: edgesim-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-mcp-api-openapi.yml
- filename: edgesim-io-order-api-openapi.yml
  format: yaml
  label: EDGeSIM Order API
  slug: edgesim-io-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-order-api-openapi.yml
- filename: edgesim-io-products-api-openapi.yml
  format: yaml
  label: EDGeSIM Products API
  slug: edgesim-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-products-api-openapi.yml
- filename: edgesim-io-quote-api-openapi.yml
  format: yaml
  label: EDGeSIM Quote API
  slug: edgesim-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-quote-api-openapi.yml
- filename: edgesim-io-refund-api-openapi.yml
  format: yaml
  label: EDGeSIM Refund API
  slug: edgesim-io-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edgesim-io/openapi/edgesim-io-refund-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EDGeSIM Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /acp/checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/refund
operation_count: 7
overview: 'EDGeSIM exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EDGeSIM
provider_slug: edgesim-io
slug: edgesim-io-agentic-access
source_filename: edgesim-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/edgesim-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/products\n  method: get\n  operationId: searchEsimProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage\n  method: get\n  operationId: listCoverageCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/quote\n  method: post\n  operationId: createDynamicEsimQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/order\n  method: get\n  operationId: lookupEsimOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/refund\n  method: post\n  operationId: requestEsimRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acp/checkout_sessions\n\
  \  method: post\n  operationId: createAcpCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/edgesim-io/agentic-access/edgesim-io-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Company
- eSIM
- Travel
- Telecommunications
- Mobile Data
- E-Commerce
- MCP
- Agentic Commerce
---
