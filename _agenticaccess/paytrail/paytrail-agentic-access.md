---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 4
api_specs:
- filename: paytrail-payment-reports-api-openapi.yml
  format: yaml
  label: Paytrail payment reports API
  slug: paytrail-payment-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-payment-reports-api-openapi.yml
- filename: paytrail-payments-api-openapi.yml
  format: yaml
  label: Paytrail Payments API
  slug: paytrail-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-payments-api-openapi.yml
- filename: paytrail-providers-api-openapi.yml
  format: yaml
  label: Paytrail Providers API
  slug: paytrail-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-providers-api-openapi.yml
- filename: paytrail-settlements-api-openapi.yml
  format: yaml
  label: Paytrail Settlements API
  slug: paytrail-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-settlements-api-openapi.yml
- filename: paytrail-token-payments-api-openapi.yml
  format: yaml
  label: Paytrail token payments API
  slug: paytrail-token-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paytrail/openapi/paytrail-token-payments-api-openapi.yml
consequence_counts:
  physical: 14
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paytrail Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/token/cit/authorization-hold
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/token/cit/charge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/token/mit/authorization-hold
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/token/mit/charge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{transactionId}/activate-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{transactionId}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{transactionId}/refund/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{transactionId}/token/commit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{transactionId}/token/revert
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /settlements/{settlementId}/payments/report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tokenization/addcard-form
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tokenization/{checkout-tokenization-id}
operation_count: 18
overview: 'Paytrail exposes 18 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 14 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paytrail
provider_slug: paytrail
slug: paytrail-agentic-access
source_filename: paytrail-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/paytrail-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 14\n    connected: 4\n  by_consequence:\n    physical: 14\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /payments\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{transactionId}\n  method: get\n  operationId: getPaymentByTransactionId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{transactionId}/refund\n  method: post\n  operationId: refundPaymentByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{transactionId}/refund/email\n  method: post\n  operationId: emailRefundPaymentByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /payments/{transactionId}/activate-invoice\n  method: post\n  operationId: activateInvoiceByTransactionId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /merchants/payment-providers\n  method: get\n  operationId: getPaymentProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/grouped-payment-providers\n  method: get\n  operationId: getGroupedPaymentProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settlements\n  method: get\n  operationId:\
  \ listSettlementIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokenization/addcard-form\n  method: post\n  operationId: addCardForm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokenization/{checkout-tokenization-id}\n  method: post\n  operationId: requestTokenForTokenizationId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /payments/token/mit/charge\n  method: post\n  operationId: tokenMitCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/token/mit/authorization-hold\n  method: post\n  operationId: tokenMitAuthorizationHold\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/token/cit/charge\n  method: post\n  operationId: tokenCitCharge\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/token/cit/authorization-hold\n  method: post\n  operationId: tokenCitAuthorizationHold\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{transactionId}/token/commit\n  method: post\n  operationId: tokenCommit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{transactionId}/token/revert\n  method: post\n  operationId: tokenRevert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/report\n  method: post\n  operationId: requestPaymentReport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settlements/{settlementId}/payments/report\n\
  \  method: post\n  operationId: requestPaymentReportBySettlementId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/paytrail/agentic-access/paytrail-agentic-access.yml
summary_line: 18 operations · 14 acting
tags:
- Payments
- Fintech
- E-Commerce
- Omnichannel
- Finland
---
