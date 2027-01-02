---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: gasrescue-io-balances-api-openapi.yml
  format: yaml
  label: gasrescue Balances API
  slug: gasrescue-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-balances-api-openapi.yml
- filename: gasrescue-io-config-api-openapi.yml
  format: yaml
  label: gasrescue Config API
  slug: gasrescue-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-config-api-openapi.yml
- filename: gasrescue-io-quote-api-openapi.yml
  format: yaml
  label: gasrescue Quote API
  slug: gasrescue-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-quote-api-openapi.yml
- filename: gasrescue-io-swap-quote-api-openapi.yml
  format: yaml
  label: gasrescue Swap Quote API
  slug: gasrescue-io-swap-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-swap-quote-api-openapi.yml
- filename: gasrescue-io-transfers-api-openapi.yml
  format: yaml
  label: gasrescue Transfers API
  slug: gasrescue-io-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-transfers-api-openapi.yml
- filename: gasrescue-io-wallet-check-api-openapi.yml
  format: yaml
  label: gasrescue Wallet Check API
  slug: gasrescue-io-wallet-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasrescue-io/openapi/gasrescue-io-wallet-check-api-openapi.yml
consequence_counts:
  physical: 2
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: gasrescue Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/transfers/{id}/submit
operation_count: 8
overview: 'gasrescue exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: gasrescue
provider_slug: gasrescue-io
slug: gasrescue-io-agentic-access
source_filename: gasrescue-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gasrescue-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/config\n  method: get\n  operationId: getConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wallet-check\n  method: post\n  operationId: checkWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/balances\n  method: post\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: post\n  operationId: quoteSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/swap-quote\n  method: post\n  operationId: quoteSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/transfers/{id}\n  method: get\n  operationId: getTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfers/{id}/sign\n  method: get\n  operationId: getSigningRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transfers/{id}/submit\n  method: post\n  operationId: submitSignatures\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gasrescue-io/agentic-access/gasrescue-io-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Stablecoins
- Cryptocurrency
- Payments
- Blockchain
- Gasless Transactions
- MCP
- AI Agents
---
