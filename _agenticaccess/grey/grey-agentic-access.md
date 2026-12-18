---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: grey-developer-api-openapi.yml
  format: yaml
  label: Grey Developer API
  slug: grey-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-developer-api-openapi.yml
- filename: grey-reference-data-api-openapi.yml
  format: yaml
  label: Grey Reference Data API
  slug: grey-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-reference-data-api-openapi.yml
- filename: grey-sandbox-api-openapi.yml
  format: yaml
  label: Grey Sandbox API
  slug: grey-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-sandbox-api-openapi.yml
- filename: grey-transactions-api-openapi.yml
  format: yaml
  label: Grey Transactions API
  slug: grey-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-transactions-api-openapi.yml
- filename: grey-wallets-api-openapi.yml
  format: yaml
  label: Grey Wallets API
  slug: grey-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grey/openapi/grey-wallets-api-openapi.yml
consequence_counts:
  physical: 3
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Grey Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/charge/p2p
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/charge/payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/charge/swap
operation_count: 12
overview: 'Grey exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Grey
provider_slug: grey
slug: grey-agentic-access
source_filename: grey-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/grey-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 3\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/grey-tags/{tag}\n  method: get\n  operationId: validateGreyTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payout-methods\n  method: get\n  operationId: listPayoutMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currency-pairs\n\
  \  method: get\n  operationId: listCurrencyPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balances\n  method: get\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sandbox/topup\n  method: post\n  operationId: sandboxTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/charge/p2p\n  method: post\n  operationId: chargeP2P\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/charge/swap\n  method: post\n  operationId: chargeSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/currency/rate\n  method: post\n  operationId: getCurrencyRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/charge/payout\n  method: post\n  operationId: chargePayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/grey/agentic-access/grey-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Company
- Fintech
- Payments
- Cross-Border Payments
- Money Transfer
- Multi-Currency Accounts
- Payouts
- Stablecoins
- Virtual Cards
- Africa
---
