---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 13
api_specs:
- filename: xpay-argus-api-openapi.yml
  format: yaml
  label: xPay Argus API
  slug: xpay-argus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-argus-api-openapi.yml
- filename: xpay-balance-api-openapi.yml
  format: yaml
  label: xPay Balance API
  slug: xpay-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-balance-api-openapi.yml
- filename: xpay-customer-api-openapi.yml
  format: yaml
  label: xPay Customer API
  slug: xpay-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-customer-api-openapi.yml
- filename: xpay-link-api-openapi.yml
  format: yaml
  label: xPay Link API
  slug: xpay-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-link-api-openapi.yml
- filename: xpay-payment-method-token-api-openapi.yml
  format: yaml
  label: xPay Payment Method Token API
  slug: xpay-payment-method-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payment-method-token-api-openapi.yml
- filename: xpay-payments-api-openapi.yml
  format: yaml
  label: xPay Payments API
  slug: xpay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-payments-api-openapi.yml
- filename: xpay-setup-method-api-openapi.yml
  format: yaml
  label: xPay Setup Method API
  slug: xpay-setup-method-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-setup-method-api-openapi.yml
- filename: xpay-subscription-api-openapi.yml
  format: yaml
  label: xPay Subscription API
  slug: xpay-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-subscription-api-openapi.yml
- filename: xpay-webhook-api-openapi.yml
  format: yaml
  label: xPay Webhook API
  slug: xpay-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay/openapi/xpay-webhook-api-openapi.yml
consequence_counts:
  physical: 8
  read: 13
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: xPay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-method-token/delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/cancel/{xIntentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/capture-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/charge-tokenised-pm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/create-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/merchant/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/s2s/charge-raw-card
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscription/merchant/one-time-charge
operation_count: 36
overview: 'xPay exposes 36 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: xPay
provider_slug: xpay
slug: xpay-agentic-access
source_filename: xpay-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/xpay-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 13\n    acting: 23\n  by_consequence:\n    read: 13\n    physical: 8\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /balance/payouts\n  method: get\n  operationId: getBalancePayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/payouts/{payoutId}\n  method: get\n  operationId: getBalancePayoutsByPayoutId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /payments/intents\n  method: get\n  operationId: getPaymentsIntents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/create-intent\n  method: post\n  operationId: postPaymentsCreateIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/capture-payment\n  method: post\n  operationId: postPaymentsCapturePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/s2s/charge-raw-card\n  method: post\n  operationId: postPaymentsS2sChargeRawCard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/v2/get-intent/{xIntentId}\n  method: get\n  operationId: getPaymentsV2GetIntentByXIntentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/merchant/refund\n  method: post\n  operationId: postPaymentsMerchantRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/refunds/{intentId}\n  method: get\n  operationId: getPaymentsRefundsByIntentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/refund/{refundId}\n  method: get\n  operationId: getPaymentsRefundByRefundId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link/merchant/generate-link\n  method: post\n  operationId: postLinkMerchantGenerateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /subscription/create\n  method: post\n  operationId: postSubscriptionCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/get-subscription/{subscriptionId}\n  method: get\n  operationId: getSubscriptionGetSubscriptionBySubscriptionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscription/merchant/cancel\n  method: post\n  operationId: postSubscriptionMerchantCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/merchant/pause\n  method: post\n  operationId: postSubscriptionMerchantPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/merchant/unpause\n  method: post\n  operationId: postSubscriptionMerchantUnpause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/merchant/one-time-charge\n  method: post\n  operationId: postSubscriptionMerchantOneTimeCharge\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/manual-retry\n  method: post\n  operationId: postSubscriptionManualRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/link/merchant/generate-link\n  method: post\n  operationId: postSubscriptionLinkMerchantGenerateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /payments/cancel/{xIntentId}\n  method: post\n  operationId: postPaymentsCancelByXIntentId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setup-method/create\n  method: post\n  operationId: postSetupMethodCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setup-method/s2s/create\n  method: post\n  operationId: postSetupMethodS2sCreate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setup-method/{setupMethodId}\n  method: get\n  operationId: getSetupMethodBySetupMethodId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/charge-tokenised-pm\n  method: post\n  operationId: postPaymentsChargeTokenisedPm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-method-token/{paymentMethodTokenId}\n  method: get\n  operationId: getPaymentMethodTokenByPaymentMethodTokenId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/{customerId}/payment-method-tokens\n  method: get\n  operationId: getCustomerByCustomerIdPaymentMethodTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer/create\n  method: post\n  operationId: postCustomerCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer/{customerId}\n  method: get\n  operationId: getCustomerByCustomerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /payment-method-token/delete\n  method: post\n  operationId: postPaymentMethodTokenDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /argus/block-fingerprint-by-intent\n  method: post\n  operationId: postArgusBlockFingerprintByIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/edit\n  method: post\n  operationId: postSubscriptionEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: post\n  operationId: postWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/{webhookConfigId}\n  method: get\n  operationId: getWebhookByWebhookConfigId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/{webhookConfigId}\n\
  \  method: put\n  operationId: putWebhookByWebhookConfigId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/{webhookConfigId}\n  method: delete\n  operationId: deleteWebhookByWebhookConfigId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xpay/agentic-access/xpay-agentic-access.yml
summary_line: 36 operations · 23 acting
tags:
- Payments
- Payment Gateway
- International Payments
- Cross-Border Payments
- Subscription
- Payment Links
- PCI DSS
- Fintech
---
