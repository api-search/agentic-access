---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: wallbit-account-details-api-openapi.yml
  format: yaml
  label: Wallbit Account Details API
  slug: wallbit-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-account-details-api-openapi.yml
- filename: wallbit-api-key-api-openapi.yml
  format: yaml
  label: Wallbit API Key API
  slug: wallbit-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-api-key-api-openapi.yml
- filename: wallbit-assets-api-openapi.yml
  format: yaml
  label: Wallbit Assets API
  slug: wallbit-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-assets-api-openapi.yml
- filename: wallbit-balance-api-openapi.yml
  format: yaml
  label: Wallbit Balance API
  slug: wallbit-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-balance-api-openapi.yml
- filename: wallbit-cards-api-openapi.yml
  format: yaml
  label: Wallbit Cards API
  slug: wallbit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-cards-api-openapi.yml
- filename: wallbit-fees-api-openapi.yml
  format: yaml
  label: Wallbit Fees API
  slug: wallbit-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-fees-api-openapi.yml
- filename: wallbit-operations-api-openapi.yml
  format: yaml
  label: Wallbit Operations API
  slug: wallbit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-operations-api-openapi.yml
- filename: wallbit-rates-api-openapi.yml
  format: yaml
  label: Wallbit Rates API
  slug: wallbit-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-rates-api-openapi.yml
- filename: wallbit-trades-api-openapi.yml
  format: yaml
  label: Wallbit Trades API
  slug: wallbit-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-trades-api-openapi.yml
- filename: wallbit-transactions-api-openapi.yml
  format: yaml
  label: Wallbit Transactions API
  slug: wallbit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-transactions-api-openapi.yml
- filename: wallbit-wallets-api-openapi.yml
  format: yaml
  label: Wallbit Wallets API
  slug: wallbit-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-wallets-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Wallbit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/public/v1/api-key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/operations/internal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/trades
operation_count: 14
overview: 'Wallbit exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 1 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wallbit
provider_slug: wallbit
slug: wallbit-agentic-access
source_filename: wallbit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wallbit-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    physical: 2\n    safety-critical: 1\n    write: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/public/v1/balance/checking\n  method: get\n  operationId: getCheckingBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/balance/stocks\n  method: get\n  operationId: getStocksBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/trades\n  method: post\n  operationId: createTrade\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/fees\n  method: post\n  operationId: getPublicFeeSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/account-details\n  method: get\n  operationId: getAccountDetails\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/wallets\n  method: get\n  operationId: getWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/rates\n  method: get\n  operationId: getPublicExchangeRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/api-key\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/public/v1/assets/{symbol}\n\
  \  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/operations/internal\n  method: post\n  operationId: internalOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/cards\n  method: get\n  operationId: listCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/cards/{cardUuid}/status\n  method: patch\n  operationId: updateCardStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wallbit/agentic-access/wallbit-agentic-access.yml
summary_line: 14 operations · 4 acting · 1 human-in-the-loop
tags:
- Banking
- Neobank
- Fintech
- Investing
- Trading
- Stocks
- Payments
- Cards
- Cryptocurrency
- Agents
---
