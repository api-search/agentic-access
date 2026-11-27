---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: opennode-charges-api-openapi.yml
  format: yaml
  label: OpenNode Charges API
  slug: opennode-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-charges-api-openapi.yml
- filename: opennode-withdrawals-api-openapi.yml
  format: yaml
  label: OpenNode Withdrawals API
  slug: opennode-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-withdrawals-api-openapi.yml
- filename: opennode-refunds-api-openapi.yml
  format: yaml
  label: OpenNode Refunds API
  slug: opennode-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-refunds-api-openapi.yml
- filename: opennode-account-api-openapi.yml
  format: yaml
  label: OpenNode Account API
  slug: opennode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-account-api-openapi.yml
- filename: opennode-static-addresses-api-openapi.yml
  format: yaml
  label: OpenNode Static Addresses API
  slug: opennode-static-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-static-addresses-api-openapi.yml
- filename: opennode-account-api-openapi.yml
  format: yaml
  label: OpenNode Account API
  slug: opennode-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-account-api-openapi.yml
- filename: opennode-charges-api-openapi.yml
  format: yaml
  label: OpenNode Charges API
  slug: opennode-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-charges-api-openapi.yml
- filename: opennode-rates-api-openapi.yml
  format: yaml
  label: OpenNode Rates API
  slug: opennode-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-rates-api-openapi.yml
- filename: opennode-refunds-api-openapi.yml
  format: yaml
  label: OpenNode Refunds API
  slug: opennode-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-refunds-api-openapi.yml
- filename: opennode-static-addresses-api-openapi.yml
  format: yaml
  label: OpenNode Static Addresses API
  slug: opennode-static-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-static-addresses-api-openapi.yml
- filename: opennode-withdrawals-api-openapi.yml
  format: yaml
  label: OpenNode Withdrawals API
  slug: opennode-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opennode/openapi/opennode-withdrawals-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenNode Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/refunds
operation_count: 14
overview: 'OpenNode exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenNode
provider_slug: opennode
slug: opennode-agentic-access
source_filename: opennode-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/opennode-account-api-openapi.yml, openapi/opennode-charges-api-openapi.yml,\n  openapi/opennode-rates-api-openapi.yml, openapi/opennode-refunds-api-openapi.yml, openapi/opennode-static-addresses-api-openapi.yml,\n  openapi/opennode-withdrawals-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    physical: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/balance\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/charges\n  method: post\n  operationId: createCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/charges\n  method: get\n  operationId: listCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/charge/{id}\n  method: get\n  operationId: getCharge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates\n  method: get\n  operationId: getExchangeRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/currencies\n  method: get\n  operationId: getSupportedCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refunds\n  method: post\n  operationId: createRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/refunds\n  method: get\n  operationId: listRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refund/{id}\n  method: get\n  operationId: getRefund\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/static-addresses\n  method: post\n  operationId: createStaticAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/static-addresses\n  method: get\n  operationId: listStaticAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/withdrawals\n  method: post\n  operationId: initiateWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/withdrawals\n  method: get\n  operationId: listWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/withdrawal/{id}\n  method: get\n  operationId: getWithdrawal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opennode/agentic-access/opennode-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Bitcoin
- Lightning Network
- Payments
- Payment Processing
- Cryptocurrency
- Fintech
- Webhook
- Invoicing
- Payouts
- LNURL
---
