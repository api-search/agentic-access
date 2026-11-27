---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 22
api_specs:
- filename: orsunpay-com-cashier-embedding-policy-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier embedding policy API
  slug: orsunpay-com-cashier-embedding-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-embedding-policy-api-openapi.yml
- filename: orsunpay-com-cashier-player-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier player API
  slug: orsunpay-com-cashier-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-player-api-openapi.yml
- filename: orsunpay-com-cashier-sessions-merchant-s2s-api-openapi.yml
  format: yaml
  label: Orsun Pay Cashier sessions (merchant S2S) API
  slug: orsunpay-com-cashier-sessions-merchant-s2s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-cashier-sessions-merchant-s2s-api-openapi.yml
- filename: orsunpay-com-payment-links-api-openapi.yml
  format: yaml
  label: Orsun Pay Payment links API
  slug: orsunpay-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-payment-links-api-openapi.yml
- filename: orsunpay-com-payments-api-openapi.yml
  format: yaml
  label: Orsun Pay Payments API
  slug: orsunpay-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-payments-api-openapi.yml
- filename: orsunpay-com-refunds-api-openapi.yml
  format: yaml
  label: Orsun Pay Refunds API
  slug: orsunpay-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-refunds-api-openapi.yml
- filename: orsunpay-com-transactions-api-openapi.yml
  format: yaml
  label: Orsun Pay Transactions API
  slug: orsunpay-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-transactions-api-openapi.yml
- filename: orsunpay-com-usage-billing-api-openapi.yml
  format: yaml
  label: Orsun Pay Usage billing API
  slug: orsunpay-com-usage-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-usage-billing-api-openapi.yml
- filename: orsunpay-com-webhooks-api-openapi.yml
  format: yaml
  label: Orsun Pay Webhooks API
  slug: orsunpay-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orsunpay-com/openapi/orsunpay-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 10
  read: 22
  safety-critical: 2
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Orsun Pay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/cashier/sessions/{id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/usage-billing/subscriptions/{id}/auto-renew/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/cashier-ui/crypto/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/cashier-ui/crypto/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/cashier-ui/operations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/cashier-ui/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-links/{id}/deactivate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment/payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment/sale
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment/{id}/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/usage-billing/subscriptions/{id}/payments/recover
operation_count: 50
overview: 'Orsun Pay exposes 50 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 16 write, 10 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Orsun Pay
provider_slug: orsunpay-com
slug: orsunpay-com-agentic-access
source_filename: orsunpay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/orsunpay-com-cashier-embedding-policy-api-openapi.yml, openapi/orsunpay-com-cashier-player-api-openapi.yml,\n  openapi/orsunpay-com-cashier-sessions-merchant-s2s-api-openapi.yml, openapi/orsunpay-com-payment-links-api-openapi.yml,\n  openapi/orsunpay-com-payments-api-openapi.yml, openapi/orsunpay-com-refunds-api-openapi.yml,\n  openapi/orsunpay-com-transactions-api-openapi.yml, openapi/orsunpay-com-usage-billing-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 22\n    acting: 28\n  by_consequence:\n    read: 22\n    physical: 10\n    write: 16\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/cashier-ui/frame-policy/{id}\n\
  \  method: get\n  operationId: CashierFrameController_policy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/crypto/invoices\n  method: post\n  operationId: CashierCryptoController_issue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/crypto/invoices/{id}\n  method: get\n  operationId: CashierCryptoController_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/crypto/quote\n  method: post\n  operationId: CashierCryptoController_quote\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/methods\n  method: get\n  operationId: CashierUiController_methods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/operations\n  method: get\n  operationId: CashierUiController_operations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/operations\n  method: post\n  operationId: CashierUiController_submit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/operations/{id}\n  method: get\n  operationId: CashierUiController_operation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/quote\n  method: post\n  operationId: CashierUiController_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/reauthorize\n  method: post\n  operationId: CashierUiController_reauthorize\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/session\n  method: get\n  operationId: CashierUiController_session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/template\n  method: get\n  operationId: CashierUiController_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/withdrawals\n  method: get\n  operationId: CashierWithdrawalController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/withdrawals\n\
  \  method: post\n  operationId: CashierWithdrawalController_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/withdrawals/choices\n  method: get\n  operationId: CashierWithdrawalController_choices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/withdrawals/quote\n  method: post\n  operationId: CashierWithdrawalController_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/withdrawals/{id}\n\
  \  method: get\n  operationId: CashierWithdrawalController_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-ui/withdrawals/{id}/cancel\n  method: post\n  operationId: CashierWithdrawalController_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier-ui/withdrawals/{id}/reconcile-reserve\n  method: post\n  operationId: CashierWithdrawalController_reconcile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/cashier/sessions\n  method: post\n  operationId: createCashierSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier/sessions/{id}/access-grants\n  method: post\n  operationId: mintCashierAccessGrant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cashier/sessions/{id}/revoke\n  method: post\n  operationId: revokeCashierSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/cashier/wallet/receipts\n  method: post\n  operationId: CashierWalletReceiptController_receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-links\n  method: get\n  operationId: listPaymentLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-links\n  method: post\n  operationId: createPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n \
  \     purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-links/{id}\n  method: get\n  operationId: getPaymentLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-links/{id}/deactivate\n  method: post\n  operationId: deactivatePaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/payment/payout\n  method: post\n  operationId: createPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment/sale\n  method: post\n  operationId: createSale\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment/{id}\n  method: get\n  operationId: getPaymentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment/{id}/refunds\n  method: get\n  operationId: listPaymentRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment/{id}/refunds\n  method: post\n  operationId: createRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/refunds/{id}\n  method: get\n  operationId: getRefund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/events\n  method: post\n  operationId: createUsageEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/invoices\n  method: get\n  operationId: listUsageInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/plans\n  method: get\n  operationId: listUsagePlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/plans\n  method: post\n  operationId:\
  \ createUsagePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions\n  method: get\n  operationId: listUsageSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/subscriptions\n  method: post\n  operationId: createUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}\n  method: get\n  operationId: getUsageSubscription\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/subscriptions/{id}/auto-renew/confirm\n  method: post\n  operationId: confirmAutoRenewUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}/auto-renew/disable\n  method: post\n  operationId: disableAutoRenewUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /v1/usage-billing/subscriptions/{id}/auto-renew/setup\n  method: post\n  operationId: setupAutoRenewUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}/cancel\n  method: post\n  operationId: cancelUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}/notifications\n  method: post\n  operationId: notificationsUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}/payments/history\n  method: get\n  operationId: paymentHistoryUsageSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage-billing/subscriptions/{id}/payments/recover\n  method: post\n  operationId: recoverPaymentUsageSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage-billing/subscriptions/{id}/sync\n  method: post\n  operationId: syncUsageSubscription\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/orsunpay-com/agentic-access/orsunpay-com-agentic-access.yml
summary_line: 50 operations · 28 acting · 2 human-in-the-loop
tags:
- Payments
- Payment Orchestration
- Checkout
- Payment Links
- Merchant Cabinet
- iGaming
- Crypto Payments
- Donations
---
