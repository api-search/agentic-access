---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 19
api_specs:
- filename: tgpaycrypto-com-app-api-openapi.yml
  format: yaml
  label: TgPay Crypto App API
  slug: tgpaycrypto-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-app-api-openapi.yml
- filename: tgpaycrypto-com-checks-api-openapi.yml
  format: yaml
  label: TgPay Crypto Checks API
  slug: tgpaycrypto-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-checks-api-openapi.yml
- filename: tgpaycrypto-com-exchange-api-openapi.yml
  format: yaml
  label: TgPay Crypto Exchange API
  slug: tgpaycrypto-com-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-exchange-api-openapi.yml
- filename: tgpaycrypto-com-invoices-api-openapi.yml
  format: yaml
  label: TgPay Crypto Invoices API
  slug: tgpaycrypto-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-invoices-api-openapi.yml
- filename: tgpaycrypto-com-subscriptions-api-openapi.yml
  format: yaml
  label: TgPay Crypto Subscriptions API
  slug: tgpaycrypto-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-subscriptions-api-openapi.yml
- filename: tgpaycrypto-com-transfers-api-openapi.yml
  format: yaml
  label: TgPay Crypto Transfers API
  slug: tgpaycrypto-com-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-transfers-api-openapi.yml
- filename: tgpaycrypto-com-withdrawal-links-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawal Links API
  slug: tgpaycrypto-com-withdrawal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawal-links-api-openapi.yml
- filename: tgpaycrypto-com-withdrawals-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawals API
  slug: tgpaycrypto-com-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawals-api-openapi.yml
consequence_counts:
  physical: 6
  read: 19
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TgPay Crypto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /createInvoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deleteInvoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refundInvoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transferBatch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /withdraw
operation_count: 35
overview: 'TgPay Crypto exposes 35 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 10 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TgPay Crypto
provider_slug: tgpaycrypto-com
slug: tgpaycrypto-com-agentic-access
source_filename: tgpaycrypto-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/tgpaycrypto-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 19\n    acting: 16\n  by_consequence:\n    read: 19\n    physical: 6\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /getMe\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getBalance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getCurrencies\n  method: get\n\
  \  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getExchangeRates\n  method: get\n  operationId: getExchangeRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getStats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /createInvoice\n  method: post\n  operationId: createInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /getInvoices\n  method: get\n  operationId: getInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getInvoicePayments\n  method: get\n  operationId: getInvoicePayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deleteInvoice\n  method: post\n  operationId: deleteInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getInvoiceAddress\n  method: post\n  operationId: getInvoiceAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refundInvoice\n  method: post\n  operationId: refundInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createCheck\n  method: post\n  operationId: createCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /editCheck\n  method: post\n  operationId: editCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deleteCheck\n  method: post\n  operationId: deleteCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getChecks\n  method: get\n  operationId: getChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer\n  method: post\n  operationId: transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferBatch\n  method: post\n  operationId: transferBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getTransfers\n  method: get\n  operationId: getTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /withdraw\n  method: post\n  operationId: withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getWithdrawals\n  method: get\n  operationId: getWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getWithdrawFees\n  method: get\n  operationId: getWithdrawFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getWithdrawAddresses\n  method: get\n  operationId: getWithdrawAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getExchangePairs\n  method: get\n  operationId: getExchangePairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getExchangeEstimate\n\
  \  method: get\n  operationId: getExchangeEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange\n  method: post\n  operationId: exchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getExchanges\n  method: get\n  operationId: getExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /createWithdrawalLink\n  method: post\n  operationId: createWithdrawalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getWithdrawalLinks\n  method: get\n  operationId: getWithdrawalLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deleteWithdrawalLink\n  method: post\n  operationId: deleteWithdrawalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createSubscriptionPlan\n  method: post\n  operationId: createSubscriptionPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /getSubscriptionPlans\n  method: get\n  operationId: getSubscriptionPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archiveSubscriptionPlan\n  method: post\n  operationId: archiveSubscriptionPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /getSubscriptions\n  method: get\n  operationId: getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cancelSubscription\n  method: post\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /updateApp\n  method: post\n  operationId: updateApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tgpaycrypto-com/agentic-access/tgpaycrypto-com-agentic-access.yml
summary_line: 35 operations · 16 acting
tags:
- Cryptocurrency
- Wallets
- Telegram
- Payments
---
