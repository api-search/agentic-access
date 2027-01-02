---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 29
api_specs:
- filename: acquired-com-account-updater-api-openapi.yml
  format: yaml
  label: Acquired Account Updater API
  slug: acquired-com-account-updater-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-account-updater-api-openapi.yml
- filename: acquired-com-authentication-api-openapi.yml
  format: yaml
  label: Acquired Authentication API
  slug: acquired-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-authentication-api-openapi.yml
- filename: acquired-com-cards-api-openapi.yml
  format: yaml
  label: Acquired Cards API
  slug: acquired-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-cards-api-openapi.yml
- filename: acquired-com-components-api-openapi.yml
  format: yaml
  label: Acquired Components API
  slug: acquired-com-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-components-api-openapi.yml
- filename: acquired-com-coupons-api-openapi.yml
  format: yaml
  label: Acquired Coupons API
  slug: acquired-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-coupons-api-openapi.yml
- filename: acquired-com-customers-api-openapi.yml
  format: yaml
  label: Acquired Customers API
  slug: acquired-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-customers-api-openapi.yml
- filename: acquired-com-direct-debit-api-openapi.yml
  format: yaml
  label: Acquired Direct Debit API
  slug: acquired-com-direct-debit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-direct-debit-api-openapi.yml
- filename: acquired-com-faster-payments-api-openapi.yml
  format: yaml
  label: Acquired Faster Payments API
  slug: acquired-com-faster-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-faster-payments-api-openapi.yml
- filename: acquired-com-hosted-checkout-api-openapi.yml
  format: yaml
  label: Acquired Hosted Checkout API
  slug: acquired-com-hosted-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-hosted-checkout-api-openapi.yml
- filename: acquired-com-pay-by-bank-api-openapi.yml
  format: yaml
  label: Acquired Pay by Bank API
  slug: acquired-com-pay-by-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-pay-by-bank-api-openapi.yml
- filename: acquired-com-payment-methods-api-openapi.yml
  format: yaml
  label: Acquired Payment Methods API
  slug: acquired-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payment-methods-api-openapi.yml
- filename: acquired-com-payments-api-openapi.yml
  format: yaml
  label: Acquired Payments API
  slug: acquired-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payments-api-openapi.yml
- filename: acquired-com-payouts-api-openapi.yml
  format: yaml
  label: Acquired Payouts API
  slug: acquired-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-payouts-api-openapi.yml
- filename: acquired-com-reports-api-openapi.yml
  format: yaml
  label: Acquired Reports API
  slug: acquired-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-reports-api-openapi.yml
- filename: acquired-com-retry-engine-api-openapi.yml
  format: yaml
  label: Acquired Retry Engine API
  slug: acquired-com-retry-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-retry-engine-api-openapi.yml
- filename: acquired-com-subscription-bills-api-openapi.yml
  format: yaml
  label: Acquired Subscription Bills API
  slug: acquired-com-subscription-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-subscription-bills-api-openapi.yml
- filename: acquired-com-subscriptions-api-openapi.yml
  format: yaml
  label: Acquired Subscriptions API
  slug: acquired-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-subscriptions-api-openapi.yml
- filename: acquired-com-tools-api-openapi.yml
  format: yaml
  label: Acquired Tools API
  slug: acquired-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-tools-api-openapi.yml
- filename: acquired-com-transactions-api-openapi.yml
  format: yaml
  label: Acquired Transactions API
  slug: acquired-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-transactions-api-openapi.yml
- filename: acquired-com-variable-recurring-payments-api-openapi.yml
  format: yaml
  label: Acquired Variable Recurring Payments API
  slug: acquired-com-variable-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acquired-com/openapi/acquired-com-variable-recurring-payments-api-openapi.yml
consequence_counts:
  physical: 26
  read: 29
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Acquired Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{customer_id}/payees
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /open-banking/mandates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /open-banking/mandates/{mandate_id}/confirm-funds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /open-banking/vrps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pay-out
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-links/{link_id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-methods/apple-pay/session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payment-sessions/{session_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_recoveries
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_recoveries/{recovery_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_recoveries/{recovery_id}/recovered
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/apple-pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/collections
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/google-pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/internal-transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/recurring
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/reuse
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /single-immediate-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /subscriptions/{subscription_id}/payment_failure_configuration
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/{subscription_id}/payment_methods
operation_count: 82
overview: 'Acquired exposes 82 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 27 write, and 26 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Acquired
provider_slug: acquired-com
slug: acquired-com-agentic-access
source_filename: acquired-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/acquired-com-api-openapi.yml, openapi/acquired-com-billing-service-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 82\n  by_action_class:\n    connected: 29\n    acting: 53\n  by_consequence:\n    read: 29\n    physical: 26\n    write: 27\n  human_in_the_loop_required: 0\noperations:\n- path: /account-updater\n  method: get\n  operationId: list-account-updater\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-updater/{id}\n  method: get\n  operationId: get-account-updater\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: create-account\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: fetch-all-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{mid}\n  method: get\n  operationId: fetch-accounts-by-mid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aspsps\n  method: get\n  operationId: fetch-aspsp\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards\n  method: get\n  operationId: fetch-all-cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{card_id}\n  method: get\n  operationId: fetch-cards-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{card_id}\n  method: put\n  operationId: update-card-details\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{card_id}/account-updater\n  method: post\n  operationId: create-account-updater-request\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: post\n  operationId: create-customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: get\n  operationId: fetch-all-customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}\n  method: get\n  operationId: fetch-customer-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}\n  method: put\n  operationId: update-customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/cards\n  method: get\n  operationId: fetch-customer-cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}/cards\n  method: post\n  operationId: create-customer-card\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /customers/{customer_id}/payees\n  method: post\n  operationId: create-payee\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login\n  method: post\n  operationId: create-login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mandates\n  method: post\n  operationId: create-a-mandate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mandates/{mandate_id}\n  method: get\n  operationId: fetch-mandate-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mandates/{mandate_id}/cancel\n  method: post\n  operationId: create-a-mandate-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-banking/mandates\n  method: post\n  operationId: create-open-banking-mandate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-banking/mandates\n  method: get\n  operationId: fetch-open-banking-mandates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-banking/mandates/{mandate_id}\n  method: get\n  operationId: fetch-mandate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-banking/mandates/{mandate_id}/confirm-funds\n  method: post\n  operationId: confirm-funds-variable-recurring-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-banking/supported-banks\n  method: get\n  operationId: fetch-open-banking-supported-banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-banking/vrps\n  method: post\n  operationId: create-variable-recurring-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-banking/vrps\n  method: get\n  operationId: fetch-open-banking-vrps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay-out\n\
  \  method: post\n  operationId: create-payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payees\n  method: get\n  operationId: fetch-all-payees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-links\n  method: post\n  operationId: create-payment-links\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /payment-links/{link_id}/send\n  method: post\n  operationId: create-a-payment-link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-methods/apple-pay/session\n  method: post\n  operationId: create-merchant-session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-sessions\n  method: post\n  operationId: create-session-id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-sessions/{session_id}\n  method: put\n  operationId: update-session-id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: post\n  operationId: create-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/apple-pay\n  method: post\n  operationId: create-apple-pay\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/collections\n  method: post\n  operationId: create-a-collection\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/credit\n  method: post\n  operationId: create-funds\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/google-pay\n  method: post\n  operationId: create-google-pay\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/internal-transfer\n  method: post\n  operationId: create-internal-transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/recurring\n  method: post\n  operationId: create-recurring-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/reuse\n  method: post\n  operationId: create-payment-stored-card\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/reconciliations\n\
  \  method: get\n  operationId: fetch-recon-reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/reconciliations/{reconciliation_id}\n  method: get\n  operationId: fetch-recon-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /single-immediate-payment\n  method: post\n  operationId: create-single-immediate-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/confirmation-of-payee\n  method: post\n  operationId: post-confirmation-of-payee\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions\n  method: get\n  operationId: fetch-all-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{transaction_id}\n  method: get\n  operationId: fetch-transaction-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{transaction_id}/cancel\n  method: post\n  operationId: create-a-direct-debit-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{transaction_id}/capture\n  method: post\n  operationId: create-capture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{transaction_id}/refund\n  method: post\n  operationId: create-refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{transaction_id}/retry\n  method: post\n  operationId: create-a-retry\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{transaction_id}/reversal\n  method: post\n  operationId: create-reversal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{transaction_id}/void\n  method: post\n  operationId: create-void\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /bills\n  method: get\n  operationId: fetch-all-bills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons\n  method: get\n  operationId: fetch-coupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons\n  method: post\n  operationId: create-coupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coupons/{coupon_id}\n  method: get\n  operationId: fetch-coupon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /coupons/{coupon_id}\n  method: delete\n  operationId: archive-coupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_recoveries\n  method: post\n  operationId: create-payment-recovery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_recoveries\n  method: get\n  operationId: fetch-payment-recoveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /payment_recoveries/{recovery_id}\n  method: get\n  operationId: fetch-payment-recovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_recoveries/{recovery_id}/cancel\n  method: post\n  operationId: cancel-payment-recovery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_recoveries/{recovery_id}/recovered\n  method: post\n  operationId: mark-payment-recovery-recovered\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions\n  method: get\n  operationId: fetch-subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions\n  method: post\n  operationId: create-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}\n  method: get\n  operationId: fetch-subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscription_id}/activate\n  method:\
  \ post\n  operationId: activate-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/bills\n  method: get\n  operationId: fetch-bills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscription_id}/bills/{bill_id}\n  method: get\n  operationId: fetch-bill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscription_id}/bills/{bill_id}/due_date\n  method: patch\n  operationId: change-bill-due-date\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/bills/{bill_id}/paid\n  method: post\n  operationId: paid-bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/bills/{bill_id}/void\n  method: post\n  operationId: void-bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/cancel\n\
  \  method: post\n  operationId: cancel-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/discount\n  method: post\n  operationId: apply-discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/discount\n  method: delete\n  operationId: remove-discount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/past_due\n  method: post\n  operationId: past-due-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/pause\n  method: post\n  operationId: pause-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/payment_failure_configuration\n  method: patch\n  operationId: update-payment-failure-configuration\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/payment_methods\n  method: post\n  operationId: add-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscription_id}/price\n  method: patch\n  operationId: update-price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/acquired-com/agentic-access/acquired-com-agentic-access.yml
summary_line: 82 operations · 53 acting
tags:
- Payments
- Recurring payments
- Subscription billing
- Developers
- Partnerships
- Open Banking
- Direct Debit
- Card Payments
---
