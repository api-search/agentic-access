---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 8
api_specs:
- filename: payfast-subscriptions-api-openapi.yml
  format: yaml
  label: PayFast Subscriptions API
  slug: payfast-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-subscriptions-api-openapi.yml
- filename: payfast-tokenization-api-openapi.yml
  format: yaml
  label: PayFast Tokenization API
  slug: payfast-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-tokenization-api-openapi.yml
- filename: payfast-transaction-history-api-openapi.yml
  format: yaml
  label: PayFast Transaction History API
  slug: payfast-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-transaction-history-api-openapi.yml
- filename: payfast-credit-card-transactions-api-openapi.yml
  format: yaml
  label: PayFast Credit Card Transactions API
  slug: payfast-credit-card-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-credit-card-transactions-api-openapi.yml
- filename: payfast-refunds-api-openapi.yml
  format: yaml
  label: PayFast Refunds API
  slug: payfast-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-refunds-api-openapi.yml
- filename: payfast-credit-card-transactions-api-openapi.yml
  format: yaml
  label: PayFast Credit Card Transactions API
  slug: payfast-credit-card-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-credit-card-transactions-api-openapi.yml
- filename: payfast-notifications-api-openapi.yml
  format: yaml
  label: PayFast Notifications API
  slug: payfast-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-notifications-api-openapi.yml
- filename: payfast-onsite-checkout-api-openapi.yml
  format: yaml
  label: PayFast Onsite Checkout API
  slug: payfast-onsite-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-onsite-checkout-api-openapi.yml
- filename: payfast-payment-form-api-openapi.yml
  format: yaml
  label: PayFast Payment Form API
  slug: payfast-payment-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-payment-form-api-openapi.yml
- filename: payfast-refunds-api-openapi.yml
  format: yaml
  label: PayFast Refunds API
  slug: payfast-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-refunds-api-openapi.yml
- filename: payfast-subscriptions-api-openapi.yml
  format: yaml
  label: PayFast Subscriptions API
  slug: payfast-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-subscriptions-api-openapi.yml
- filename: payfast-tokenization-api-openapi.yml
  format: yaml
  label: PayFast Tokenization API
  slug: payfast-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-tokenization-api-openapi.yml
- filename: payfast-transaction-history-api-openapi.yml
  format: yaml
  label: PayFast Transaction History API
  slug: payfast-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfast/openapi/payfast-transaction-history-api-openapi.yml
consequence_counts:
  physical: 5
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PayFast Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /eng/process
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /onsite/process
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refunds/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/{token}/adhoc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/{token}/adhoc
operation_count: 17
overview: 'PayFast exposes 17 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PayFast
provider_slug: payfast
slug: payfast-agentic-access
source_filename: payfast-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/payfast-credit-card-transactions-api-openapi.yml, openapi/payfast-notifications-api-openapi.yml,\n  openapi/payfast-onsite-checkout-api-openapi.yml, openapi/payfast-payment-form-api-openapi.yml,\n  openapi/payfast-refunds-api-openapi.yml, openapi/payfast-subscriptions-api-openapi.yml, openapi/payfast-tokenization-api-openapi.yml,\n  openapi/payfast-transaction-history-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 8\n    acting: 9\n  by_consequence:\n    read: 8\n    physical: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /process/query/{token}\n  method: get\n  operationId: fetchCreditCardTransaction\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eng/query/validate\n  method: post\n  operationId: validateITN\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /onsite/process\n  method: post\n  operationId: generatePaymentIdentifier\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eng/process\n  method: post\n  operationId: initiatePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refunds/{id}\n  method: get\n  operationId: fetchRefund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds/{id}\n  method: post\n  operationId: createRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/fetch\n  method: get\n  operationId: fetchSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /subscriptions/{token}/pause\n  method: put\n  operationId: pauseSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/unpause\n  method: put\n  operationId: unpauseSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/cancel\n  method: put\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/update\n  method: patch\n  operationId: updateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/adhoc\n  method: post\n  operationId: adhocSubscriptionCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{token}/adhoc\n  method: post\n  operationId: adhocSubscriptionCharge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/history\n  method: get\n  operationId: getTransactionHistoryRange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/history/daily\n  method: get\n  operationId: getDailyTransactionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/history/weekly\n  method: get\n  operationId: getWeeklyTransactionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/history/monthly\n  method: get\n  operationId: getMonthlyTransactionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/payfast/agentic-access/payfast-agentic-access.yml
summary_line: 17 operations · 9 acting
tags:
- Payments
- Payment Gateway
- South Africa
- Subscription
- Recurring Billing
- Tokenization
- Instant EFT
- QR Code Payments
- Refunds
- Fintech
---
