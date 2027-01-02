---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: pinkwallet-com-balances-api-openapi.yml
  format: yaml
  label: PinkWallet Balances API
  slug: pinkwallet-com-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-balances-api-openapi.yml
- filename: pinkwallet-com-bank-accounts-api-openapi.yml
  format: yaml
  label: PinkWallet Bank Accounts API
  slug: pinkwallet-com-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-bank-accounts-api-openapi.yml
- filename: pinkwallet-com-buy-crypto-api-openapi.yml
  format: yaml
  label: PinkWallet Buy Crypto API
  slug: pinkwallet-com-buy-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-buy-crypto-api-openapi.yml
- filename: pinkwallet-com-convert-api-openapi.yml
  format: yaml
  label: PinkWallet Convert API
  slug: pinkwallet-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-convert-api-openapi.yml
- filename: pinkwallet-com-payment-links-api-openapi.yml
  format: yaml
  label: PinkWallet Payment Links API
  slug: pinkwallet-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-payment-links-api-openapi.yml
- filename: pinkwallet-com-transactions-api-openapi.yml
  format: yaml
  label: PinkWallet Transactions API
  slug: pinkwallet-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinkwallet-com/openapi/pinkwallet-com-transactions-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PinkWallet Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /buy_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links/{id}/cancel
operation_count: 16
overview: 'PinkWallet exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PinkWallet
provider_slug: pinkwallet-com
slug: pinkwallet-com-agentic-access
source_filename: pinkwallet-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pinkwallet-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 6\n    connected: 10\n  by_consequence:\n    physical: 3\n    read: 10\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /payment_links\n  method: post\n  operationId: createPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_links\n  method: get\n \
  \ operationId: listPaymentLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links/{id}\n  method: get\n  operationId: retrievePaymentLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links/{id}/cancel\n  method: post\n  operationId: cancelPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /accounts/{id}\n  method: get\n  operationId: retrieveAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /convert/quotes\n  method: post\n  operationId: createConvertQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert/{id}\n  method: get\n  operationId:\
  \ retrieveConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/assets\n  method: get\n  operationId: listBuyAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buy/quotes\n  method: post\n  operationId: createBuyQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buy_orders\n  method: post\n  operationId: createBuyOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buy_orders/{id}\n  method: get\n  operationId: retrieveBuyOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balances\n  method: get\n  operationId: listBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{id}\n  method: get\n  operationId: retrieveTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pinkwallet-com/agentic-access/pinkwallet-com-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Fintech
- Banking
- Payments
- Artificial Intelligence
- Cryptocurrency
---
