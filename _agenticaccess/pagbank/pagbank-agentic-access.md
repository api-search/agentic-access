---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 20
api_specs:
- filename: pagbank-accounts-api-openapi.yml
  format: yaml
  label: PagBank Accounts API
  slug: pagbank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-accounts-api-openapi.yml
- filename: pagbank-charges-api-openapi.yml
  format: yaml
  label: PagBank Charges API
  slug: pagbank-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-charges-api-openapi.yml
- filename: pagbank-checkout-api-openapi.yml
  format: yaml
  label: PagBank Checkout API
  slug: pagbank-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-checkout-api-openapi.yml
- filename: pagbank-connect-api-openapi.yml
  format: yaml
  label: PagBank Connect API
  slug: pagbank-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-connect-api-openapi.yml
- filename: pagbank-coupons-api-openapi.yml
  format: yaml
  label: PagBank Coupons API
  slug: pagbank-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-coupons-api-openapi.yml
- filename: pagbank-invoices-api-openapi.yml
  format: yaml
  label: PagBank Invoices API
  slug: pagbank-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-invoices-api-openapi.yml
- filename: pagbank-orders-api-openapi.yml
  format: yaml
  label: PagBank Orders API
  slug: pagbank-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-orders-api-openapi.yml
- filename: pagbank-plans-api-openapi.yml
  format: yaml
  label: PagBank Plans API
  slug: pagbank-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-plans-api-openapi.yml
- filename: pagbank-public-keys-api-openapi.yml
  format: yaml
  label: PagBank Public Keys API
  slug: pagbank-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-public-keys-api-openapi.yml
- filename: pagbank-refunds-api-openapi.yml
  format: yaml
  label: PagBank Refunds API
  slug: pagbank-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-refunds-api-openapi.yml
- filename: pagbank-subscribers-api-openapi.yml
  format: yaml
  label: PagBank Subscribers API
  slug: pagbank-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-subscribers-api-openapi.yml
- filename: pagbank-subscriptions-api-openapi.yml
  format: yaml
  label: PagBank Subscriptions API
  slug: pagbank-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagbank/openapi/pagbank-subscriptions-api-openapi.yml
consequence_counts:
  physical: 9
  read: 20
  safety-critical: 1
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PagBank Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /tokens/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts/{id}/activate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts/{id}/deactivate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/charges/{charge_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/charges/{charge_id}/capture
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscribers/{id}/payment-method
operation_count: 47
overview: 'PagBank exposes 47 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 17 write, 9 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PagBank
provider_slug: pagbank
slug: pagbank-agentic-access
source_filename: pagbank-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/pagbank-accounts-api-openapi.yml, openapi/pagbank-charges-api-openapi.yml, openapi/pagbank-checkout-api-openapi.yml,\n  openapi/pagbank-connect-api-openapi.yml, openapi/pagbank-coupons-api-openapi.yml, openapi/pagbank-invoices-api-openapi.yml,\n  openapi/pagbank-orders-api-openapi.yml, openapi/pagbank-plans-api-openapi.yml, openapi/pagbank-public-keys-api-openapi.yml,\n  openapi/pagbank-refunds-api-openapi.yml, openapi/pagbank-subscribers-api-openapi.yml, openapi/pagbank-subscriptions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    acting: 27\n    connected: 20\n  by_consequence:\n    write: 17\n    read: 20\n    physical: 9\n    safety-critical:\
  \ 1\n  human_in_the_loop_required: 1\noperations:\n- path: /accounts\n  method: post\n  operationId: postAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: get\n  operationId: getAccountsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/charges\n  method: post\n  operationId: postOrdersByOrderIdCharges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /orders/{order_id}/charges/{charge_id}/capture\n  method: post\n  operationId: postOrdersByOrderIdChargesByChargeIdCapture\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/charges/{charge_id}/cancel\n  method: post\n  operationId: postOrdersByOrderIdChargesByChargeIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /charges/{charge_id}/fees\n\
  \  method: get\n  operationId: getChargesByChargeIdFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts\n  method: post\n  operationId: postCheckouts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/{id}\n  method: get\n  operationId: getCheckoutsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/{id}/activate\n  method: post\n  operationId: postCheckoutsByIdActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/{id}/deactivate\n  method: post\n  operationId: postCheckoutsByIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: post\n  operationId: postApplications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /applications/{id}\n  method: get\n  operationId: getApplicationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /authorization\n  method: get\n  operationId: getAuthorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: post\n  operationId: postTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/refresh\n  method: post\n  operationId: postTokensRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/revoke\n  method: post\n  operationId: postTokensRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /coupons\n  method: post\n  operationId: postCoupons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coupons\n  method: get\n  operationId: getCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons/{id}\n  method: get\n  operationId: getCouponsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}/invoices\n  method: get\n  operationId: getSubscriptionsByIdInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}\n  method: get\n  operationId: getInvoicesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: postOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}\n  method: get\n  operationId: getOrdersByOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans\n  method: post\n  operationId: postPlans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: get\n  operationId: getPlansById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans/{id}\n  method: put\n  operationId: putPlansById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans/{id}/activate\n  method: put\n  operationId: putPlansByIdActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /plans/{id}/deactivate\n  method: put\n  operationId: putPlansByIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public-keys\n  method: post\n  operationId: postPublicKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public-keys/{id}\n  method: get\n  operationId: getPublicKeysById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds\n  method: post\n  operationId: postRefunds\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refunds\n  method: get\n  operationId: getRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds/{id}\n  method: get\n  operationId: getRefundsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscribers\n  method: post\n  operationId: postSubscribers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers\n  method: get\n  operationId: getSubscribers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscribers/{id}\n  method: get\n  operationId: getSubscribersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscribers/{id}\n  method: put\n  operationId: putSubscribersById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{id}/payment-method\n  method: put\n  operationId: putSubscribersByIdPaymentMethod\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions\n  method: post\n  operationId: postSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions\n  method: get\n  operationId: getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: get\n  operationId: getSubscriptionsById\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: put\n  operationId: putSubscriptionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{id}/cancel\n  method: put\n  operationId: putSubscriptionsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{id}/suspend\n  method: put\n  operationId: putSubscriptionsByIdSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{id}/activate\n  method: put\n  operationId: putSubscriptionsByIdActivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pagbank/agentic-access/pagbank-agentic-access.yml
summary_line: 47 operations · 27 acting · 1 human-in-the-loop
tags:
- Payments
- Digital Banking
- Brazil
- Pix
- Fintech
- E-Commerce
- Point-of-Sale
- Recurring Payments
- Boleto
---
