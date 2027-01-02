---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: madebydevx-com-credit-api-openapi.yml
  format: yaml
  label: DevX Credit API
  slug: madebydevx-com-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-credit-api-openapi.yml
- filename: madebydevx-com-ensure-api-openapi.yml
  format: yaml
  label: DevX Ensure API
  slug: madebydevx-com-ensure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-ensure-api-openapi.yml
- filename: madebydevx-com-gas-api-openapi.yml
  format: yaml
  label: DevX Gas API
  slug: madebydevx-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-gas-api-openapi.yml
- filename: madebydevx-com-health-api-openapi.yml
  format: yaml
  label: DevX Health API
  slug: madebydevx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-health-api-openapi.yml
- filename: madebydevx-com-order-api-openapi.yml
  format: yaml
  label: DevX Order API
  slug: madebydevx-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-order-api-openapi.yml
- filename: madebydevx-com-quote-api-openapi.yml
  format: yaml
  label: DevX Quote API
  slug: madebydevx-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-quote-api-openapi.yml
- filename: madebydevx-com-status-api-openapi.yml
  format: yaml
  label: DevX Status API
  slug: madebydevx-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-status-api-openapi.yml
- filename: madebydevx-com-wallet-api-openapi.yml
  format: yaml
  label: DevX Wallet API
  slug: madebydevx-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/madebydevx-com/openapi/madebydevx-com-wallet-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DevX Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'DevX exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DevX
provider_slug: madebydevx-com
slug: madebydevx-com-agentic-access
source_filename: madebydevx-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/madebydevx-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/gas\n  method: get\n  operationId: buyGas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gas\n  method: post\n  operationId: buyGasPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote\n  method: get\n  operationId: quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ensure\n  method: get\n  operationId: ensureGas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet\n  method: get\n  operationId: wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credit\n  method: get\n  operationId: buyCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credit\n  method: post\n  operationId: buyCreditPost\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credit/message\n  method: get\n  operationId: creditMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order\n  method: get\n  operationId: order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/madebydevx-com/agentic-access/madebydevx-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- AI Agents
- Payments
- x402
- Cryptocurrency
- Blockchain
- Gas
- MCP
- A2A
---
