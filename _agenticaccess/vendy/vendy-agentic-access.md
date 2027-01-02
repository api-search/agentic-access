---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 42
api_specs:
- filename: vendy-auth-api-openapi.yml
  format: yaml
  label: Vendy Auth API
  slug: vendy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-auth-api-openapi.yml
- filename: vendy-bank-api-openapi.yml
  format: yaml
  label: Vendy Bank API
  slug: vendy-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-bank-api-openapi.yml
- filename: vendy-banks-api-openapi.yml
  format: yaml
  label: Vendy Banks API
  slug: vendy-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-banks-api-openapi.yml
- filename: vendy-dedicated-accounts-api-openapi.yml
  format: yaml
  label: Vendy Dedicated Accounts API
  slug: vendy-dedicated-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-dedicated-accounts-api-openapi.yml
- filename: vendy-payout-account-api-openapi.yml
  format: yaml
  label: Vendy Payout Account API
  slug: vendy-payout-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-account-api-openapi.yml
- filename: vendy-payout-api-openapi.yml
  format: yaml
  label: Vendy Payout API
  slug: vendy-payout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payout-api-openapi.yml
- filename: vendy-payouts-api-openapi.yml
  format: yaml
  label: Vendy Payouts API
  slug: vendy-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-payouts-api-openapi.yml
- filename: vendy-public-api-openapi.yml
  format: yaml
  label: Vendy Public API
  slug: vendy-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-public-api-openapi.yml
- filename: vendy-reversals-api-openapi.yml
  format: yaml
  label: Vendy Reversals API
  slug: vendy-reversals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-reversals-api-openapi.yml
- filename: vendy-subscription-api-openapi.yml
  format: yaml
  label: Vendy Subscription API
  slug: vendy-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-subscription-api-openapi.yml
- filename: vendy-transactions-api-openapi.yml
  format: yaml
  label: Vendy Transactions API
  slug: vendy-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transactions-api-openapi.yml
- filename: vendy-transfers-api-openapi.yml
  format: yaml
  label: Vendy Transfers API
  slug: vendy-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-transfers-api-openapi.yml
- filename: vendy-wallet-transfers-api-openapi.yml
  format: yaml
  label: Vendy Wallet Transfers API
  slug: vendy-wallet-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallet-transfers-api-openapi.yml
- filename: vendy-wallets-api-openapi.yml
  format: yaml
  label: Vendy Wallets API
  slug: vendy-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-wallets-api-openapi.yml
- filename: vendy-webhooks-api-openapi.yml
  format: yaml
  label: Vendy Webhooks API
  slug: vendy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendy/openapi/vendy-webhooks-api-openapi.yml
consequence_counts:
  physical: 18
  read: 42
  safety-critical: 1
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Vendy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /billing/{businessId}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/checkout-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/customers/{id}/payment-methods/{pmId}/default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/customers/{id}/payment-methods/{pmId}/remove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/customers/{id}/update-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/invoices/{id}/mark-uncollectible
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/invoices/{id}/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/{businessId}/invoices/{id}/void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dedicated-accounts/{businessId}/{accountNumber}/fund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dedicated-accounts/{businessId}/{accountNumber}/sweep
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payout-account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payout-account/remove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payout/cancel-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/transactions/payment-url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transactions/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfers/validate/account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfers/{businessId}/bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfers/{businessId}/single
operation_count: 89
overview: 'Vendy exposes 89 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 28 write, 18 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vendy
provider_slug: vendy
slug: vendy-agentic-access
source_filename: vendy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vendy-core-openapi.yml, openapi/vendy-reversals-openapi.yml, openapi/vendy-subscription-openapi.yml,\n  openapi/vendy-transfers-openapi.yml, openapi/vendy-wallet-transfers-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    connected: 42\n    acting: 47\n  by_consequence:\n    read: 42\n    physical: 18\n    write: 28\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /dedicated-accounts/providers\n  method: get\n  operationId: get_dedicated-accounts-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banks\n\
  \  method: get\n  operationId: bank-codes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payout/cancel-payout\n  method: post\n  operationId: cancel-payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/transactions/payment-url\n  method: post\n  operationId: chatbot-payments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /dedicated-accounts/{businessId}/create\n  method: post\n  operationId: post_dedicated-accounts-businessid-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payout-account\n  method: post\n  operationId: create-payouts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payout-account\n  method: get\n  operationId: get-payout-method\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/create-wallet\n  method: post\n  operationId: create-wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/create-webhook\n  method: post\n  operationId: create-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dedicated-accounts/{businessId}/deactivate\n  method: post\n  operationId: post_dedicated-accounts-businessid-deactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dedicated-accounts/{businessId}/{accountId}/history\n  method: get\n  operationId: get_dedicated-accounts-businessid-accountid-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dedicated-accounts/{businessId}/{accountId}\n  method: get\n  operationId: get_dedicated-accounts-businessid-accountid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/delete-webhook\n  method: post\n  operationId: delete-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dedicated-accounts/{businessId}\n  method: get\n  operationId: get_dedicated-accounts-businessid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/{id}\n  method: get\n  operationId: get-payout-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts\n  method: get\n  operationId: get-payouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/channels\n  method: get\n  operationId: get-supported-channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /transactions/{id}\n  method: get\n  operationId: get-transaction-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: get\n  operationId: get-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/{businessId}\n  method: get\n  operationId: get-wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/get-webhook\n  method: get\n  operationId: get-webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/get-webhooks\n  method: get\n  operationId: get-webhooks\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/initiate\n  method: post\n  operationId: initiate-transaction-1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payout-account/remove\n  method: post\n  operationId: remove-bank\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payout\n  method: post\n  operationId: request-payouts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/search\n  method: get\n  operationId: search-transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dedicated-accounts/test-inflow\n  method: post\n  operationId: post_dedicated-accounts-test-inflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/test-virtual-accounts\n  method: post\n  operationId:\
  \ post_transactions-test-virtual-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/test-virtual-accounts-1\n  method: post\n  operationId: post_transactions-test-virtual-accounts-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/update-webhook\n  method: post\n  operationId: update-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank/validate\n  method: get\n  operationId: validate-bank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/status\n  method: get\n  operationId: verify-auth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/virtual-accounts\n  method: post\n  operationId: virtual-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallets/history/{walletId}\n  method: get\n  operationId: wallet-history\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reversals/create\n  method: post\n  operationId: createReversal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reversals\n  method: get\n  operationId: listReversals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/subscriptions/{id}/discount\n  method: post\n  operationId: subscriptionApplyDiscount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/products/{id}/archive\n  method: post\n  operationId: subscriptionArchiveProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/cancel\n  method: post\n  operationId: subscriptionCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/change\n  method: post\n  operationId: subscriptionChange\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/checkout-sessions\n  method: post\n  operationId: subscriptionCreateCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/prices\n  method: post\n  operationId: subscriptionCreatePrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /billing/{businessId}/prices\n  method: get\n  operationId: subscriptionListPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/products\n  method: post\n  operationId: subscriptionCreateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/products\n  method: get\n  operationId: subscriptionListProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/subscriptions\n  method: post\n  operationId: subscriptionCreate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions\n  method: get\n  operationId: subscriptionList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/disable\n  method: post\n  operationId: subscriptionDisable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /billing/{businessId}/enable\n  method: post\n  operationId: subscriptionEnable\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/customers/{id}\n  method: get\n  operationId: subscriptionGetCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/invoices/{id}\n  method: get\n  operationId: subscriptionGetInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/prices/{id}\n  method: get\n  operationId: subscriptionGetPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/prices/{id}\n\
  \  method: post\n  operationId: subscriptionUpdatePrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/products/{id}\n  method: get\n  operationId: subscriptionGetProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/products/{id}\n  method: post\n  operationId: subscriptionUpdateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/settings\n\
  \  method: get\n  operationId: subscriptionGetSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/settings\n  method: post\n  operationId: subscriptionUpdateSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}\n  method: get\n  operationId: subscriptionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/customers\n  method: get\n  operationId: subscriptionListCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/invoices\n  method: get\n  operationId: subscriptionListInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/customers/{id}/payment-methods\n  method: get\n  operationId: subscriptionListPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/invoices/{id}/mark-uncollectible\n  method: post\n  operationId: subscriptionMarkInvoiceUncollectible\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /billing/{businessId}/metrics/churn-risk\n  method: get\n  operationId: subscriptionMetricsChurnRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/metrics/overview\n  method: get\n  operationId: subscriptionMetricsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/metrics/timeseries\n  method: get\n  operationId: subscriptionMetricsTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/collection/pause-all\n  method: post\n  operationId: subscriptionPauseAllCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/pause-collection\n  method: post\n  operationId: subscriptionPauseCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/preview-change\n  method: post\n  operationId: subscriptionPreviewChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/subscriptions/{id}/reactivate\n  method: post\n  operationId: subscriptionReactivate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/discount/remove\n  method: post\n  operationId: subscriptionRemoveDiscount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/customers/{id}/payment-methods/{pmId}/remove\n  method: post\n  operationId: subscriptionRemovePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/collection/resume-all\n  method: post\n  operationId: subscriptionResumeAllCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/subscriptions/{id}/resume-collection\n  method: post\n  operationId: subscriptionResumeCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/invoices/{id}/retry\n  method: post\n\
  \  operationId: subscriptionRetryInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/customers/{id}/update-link\n  method: post\n  operationId: subscriptionSendUpdateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/customers/{id}/payment-methods/{pmId}/default\n  method: post\n  operationId: subscriptionSetDefaultPaymentMethod\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/{businessId}/status\n  method: get\n  operationId: subscriptionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/{businessId}/invoices/{id}/void\n  method: post\n  operationId: subscriptionVoidInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfers/{businessId}/bulk\n\
  \  method: post\n  operationId: createBulkTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfers/{businessId}/{refid}\n  method: get\n  operationId: getTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfers/banks\n  method: get\n  operationId: listTransferBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfers/{businessId}\n  method: get\n  operationId: listTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfers/{businessId}/single\n  method: post\n  operationId: createSingleTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfers/validate/account\n  method: post\n  operationId: validateTransferAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dedicated-accounts/{businessId}/{accountNumber}/fund\n  method: post\n  operationId: fundDedicatedAccount\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallets/{businessId}/transfers/{reference}\n  method: get\n  operationId: getWalletTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/{businessId}/transfers\n  method: get\n  operationId: listWalletTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/{businessId}/transfers/quote\n  method: get\n  operationId: quoteWalletTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dedicated-accounts/{businessId}/{accountNumber}/sweep\n  method: post\n  operationId: sweepDedicatedAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vendy/agentic-access/vendy-agentic-access.yml
summary_line: 89 operations · 47 acting · 1 human-in-the-loop
tags:
- Company
- Payments
- Social Commerce
- Conversational Commerce
- Agentic Payments
- Virtual Accounts
- Payouts
- Subscription
- Fintech
- Nigeria
---
