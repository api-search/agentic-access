---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 21
api_specs:
- filename: payzum-com-buyer-api-openapi.yml
  format: yaml
  label: Payzum Buyer API
  slug: payzum-com-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-buyer-api-openapi.yml
- filename: payzum-com-export-api-openapi.yml
  format: yaml
  label: Payzum Export API
  slug: payzum-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-export-api-openapi.yml
- filename: payzum-com-mass-payout-evm-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Evm API
  slug: payzum-com-mass-payout-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-evm-api-openapi.yml
- filename: payzum-com-mass-payout-utxo-api-openapi.yml
  format: yaml
  label: Payzum Mass Payout Utxo API
  slug: payzum-com-mass-payout-utxo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-mass-payout-utxo-api-openapi.yml
- filename: payzum-com-nc-payout-api-openapi.yml
  format: yaml
  label: Payzum Nc Payout API
  slug: payzum-com-nc-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-nc-payout-api-openapi.yml
- filename: payzum-com-operator-api-openapi.yml
  format: yaml
  label: Payzum Operator API
  slug: payzum-com-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-operator-api-openapi.yml
- filename: payzum-com-payments-api-openapi.yml
  format: yaml
  label: Payzum Payments API
  slug: payzum-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-payments-api-openapi.yml
- filename: payzum-com-public-api-openapi.yml
  format: yaml
  label: Payzum Public API
  slug: payzum-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-public-api-openapi.yml
- filename: payzum-com-x402-api-openapi.yml
  format: yaml
  label: Payzum X402 API
  slug: payzum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payzum-com/openapi/payzum-com-x402-api-openapi.yml
consequence_counts:
  physical: 13
  read: 21
  safety-critical: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Payzum Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/evm-mass-payout/{id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evm-mass-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evm-mass-payout/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evm-mass-payout/{id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evm-mass-payout/{id}/refresh-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/evm-mass-payout/{id}/retry-failed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mass-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mass-payout/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mass-payout/{id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mass-payout/{id}/refresh-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mass-payout/{id}/retry-failed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/nc-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/nc-payout/{id}/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment
operation_count: 35
overview: 'Payzum exposes 35 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 13 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Payzum
provider_slug: payzum-com
slug: payzum-com-agentic-access
source_filename: payzum-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/payzum-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 21\n    acting: 14\n  by_consequence:\n    read: 21\n    physical: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currencies\n  method:\
  \ get\n  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate\n  method: get\n  operationId: getEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/min-amount\n  method: get\n  operationId: getMinAmount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{paymentId}/status\n  method: get\n  operationId: getInvoiceStatusPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment/{idOrOrderId}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/discovery\n  method: get\n  operationId: getX402Discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mass-payout\n  method: post\n  operationId: createMassPayout\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mass-payout\n  method: get\n  operationId: listMassPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mass-payout/{id}\n  method: get\n  operationId: getMassPayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mass-payout/{id}/confirm\n  method: post\n  operationId: confirmMassPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mass-payout/{id}/cancel\n  method: post\n  operationId: cancelMassPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mass-payout/{id}/refresh-quote\n  method: post\n  operationId: refreshMassPayoutQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/mass-payout/{id}/recipients\n  method: get\n  operationId: getMassPayoutRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mass-payout/{id}/report.csv\n  method: get\n  operationId: getMassPayoutReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mass-payout/{id}/retry-failed\n  method: post\n  operationId: retryMassPayoutFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evm-mass-payout\n  method: post\n  operationId: createEvmMassPayout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evm-mass-payout\n  method: get\n  operationId: listEvmMassPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evm-mass-payout/{id}\n  method: get\n  operationId: getEvmMassPayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evm-mass-payout/{id}/recipients\n  method: get\n  operationId: getEvmRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/evm-mass-payout/{id}/deposit-instructions\n  method: get\n  operationId: getEvmDepositInstructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evm-mass-payout/{id}/confirm\n  method: post\n  operationId: confirmEvmMassPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evm-mass-payout/{id}/cancel\n  method: post\n  operationId: cancelEvmMassPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evm-mass-payout/{id}/refresh-quote\n  method: post\n  operationId: refreshEvmQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evm-mass-payout/{id}/refund\n  method: post\n  operationId: refundEvmMassPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/evm-mass-payout/{id}/retry-failed\n\
  \  method: post\n  operationId: retryEvmFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nc-payout\n  method: post\n  operationId: createNcPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nc-payout/{id}\n  method: get\n  operationId: getNcPayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/nc-payout/{id}/submit\n  method: post\n  operationId: submitNcPayout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/export/accounting\n  method: get\n  operationId: exportAccounting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/reports/{month}\n  method: get\n  operationId: downloadReport\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/payzum-com/agentic-access/payzum-com-agentic-access.yml
summary_line: 35 operations · 14 acting · 1 human-in-the-loop
tags:
- Payments
- Cryptocurrency
- Payment Gateway
- Stablecoins
- Checkout
- Webhook
- Payouts
- x402
---
