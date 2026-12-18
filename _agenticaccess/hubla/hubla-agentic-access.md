---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 27
api_specs:
- filename: hubla-co-productions-api-openapi.yml
  format: yaml
  label: Hubla Co Productions API
  slug: hubla-co-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-co-productions-api-openapi.yml
- filename: hubla-coupons-api-openapi.yml
  format: yaml
  label: Hubla Coupons API
  slug: hubla-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-coupons-api-openapi.yml
- filename: hubla-financial-api-openapi.yml
  format: yaml
  label: Hubla Financial API
  slug: hubla-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-financial-api-openapi.yml
- filename: hubla-integrations-api-openapi.yml
  format: yaml
  label: Hubla Integrations API
  slug: hubla-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-integrations-api-openapi.yml
- filename: hubla-invoices-api-openapi.yml
  format: yaml
  label: Hubla Invoices API
  slug: hubla-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-invoices-api-openapi.yml
- filename: hubla-leads-api-openapi.yml
  format: yaml
  label: Hubla Leads API
  slug: hubla-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-leads-api-openapi.yml
- filename: hubla-members-api-openapi.yml
  format: yaml
  label: Hubla Members API
  slug: hubla-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-members-api-openapi.yml
- filename: hubla-offers-api-openapi.yml
  format: yaml
  label: Hubla Offers API
  slug: hubla-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-offers-api-openapi.yml
- filename: hubla-participants-api-openapi.yml
  format: yaml
  label: Hubla Participants API
  slug: hubla-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-participants-api-openapi.yml
- filename: hubla-products-api-openapi.yml
  format: yaml
  label: Hubla Products API
  slug: hubla-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-products-api-openapi.yml
- filename: hubla-refunds-api-openapi.yml
  format: yaml
  label: Hubla Refunds API
  slug: hubla-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-refunds-api-openapi.yml
- filename: hubla-smart-installments-api-openapi.yml
  format: yaml
  label: Hubla Smart Installments API
  slug: hubla-smart-installments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-smart-installments-api-openapi.yml
- filename: hubla-subscription-api-openapi.yml
  format: yaml
  label: Hubla Subscription API
  slug: hubla-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubla/openapi/hubla-subscription-api-openapi.yml
consequence_counts:
  physical: 1
  read: 27
  safety-critical: 2
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Hubla Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/coupons/{couponId}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/subscriptions/{id}/disable-auto-renew
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices
operation_count: 46
overview: 'Hubla exposes 46 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 16 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hubla
provider_slug: hubla
slug: hubla-agentic-access
source_filename: hubla-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/hubla-public-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 27\n    acting: 19\n  by_consequence:\n    read: 27\n    write: 16\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/{productId}/members\n  method: get\n  operationId: MemberController_getMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{productId}/members/invites\n  method: post\n  operationId: MemberController_inviteMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{productId}/members/invites/cancel\n  method: put\n  operationId: MemberController_cancelInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{productId}/participants\n  method: get\n  operationId: ParticipantController_getParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/list\n  method: post\n  operationId: ProductController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{productId}\n  method: get\n  operationId: ProductController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{productId}\n  method: patch\n  operationId: ProductController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}\n  method: delete\n  operationId: ProductController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/products\n  method: post\n  operationId: ProductController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}/status\n  method: patch\n  operationId: ProductController_changeStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}/offers\n  method: get\n  operationId: OfferController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/products/{productId}/offers\n  method: post\n  operationId: OfferController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}/offers/{offerId}\n  method: put\n  operationId: OfferController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}/offers/{offerId}\n  method: delete\n  operationId: OfferController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}/offers/{offerId}\n  method: get\n  operationId: OfferController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{productId}/offers/{offerId}/installments-simulation\n  method: get\n  operationId: OfferController_simulateInstallments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/create-free-subscription\n  method: post\n  operationId: SubscriptionController_createFreeSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}\n  method: get\n  operationId: SubscriptionController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{id}/deactivate\n  method: patch\n  operationId: SubscriptionController_deactivateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}/disable-auto-renew\n  method: patch\n  operationId: SubscriptionController_disableAutoRenew\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/subscriptions/{id}/add-credits\n  method: patch\n  operationId: SubscriptionController_addCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices\n  method: post\n  operationId: InvoiceController_createStandalone\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/list\n\
  \  method: post\n  operationId: InvoiceController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{id}\n  method: get\n  operationId: InvoiceController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-installments/list\n  method: post\n  operationId: SmartInstallmentController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-installments/{id}\n  method: get\n  operationId: SmartInstallmentController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-installments/{id}/invoices\n  method: get\n  operationId:\
  \ SmartInstallmentController_listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/list\n  method: post\n  operationId: LeadController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: post\n  operationId: LeadController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leads/{id}\n  method: get\n  operationId: LeadController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refunds/list\n\
  \  method: post\n  operationId: RefundController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coupons/list\n  method: post\n  operationId: CouponController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coupons/{couponId}\n  method: get\n  operationId: CouponController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coupons/{couponId}\n  method: delete\n  operationId: CouponController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/coupons\n  method: post\n  operationId: CouponController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/coupons/{couponId}/enable\n  method: patch\n  operationId: CouponController_enable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/coupons/{couponId}/disable\n  method: patch\n  operationId: CouponController_disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/coproductions\n  method: get\n  operationId: CoproductionController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coproductions/{productId}\n  method: get\n  operationId: CoproductionController_getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financial/balances\n  method: get\n  operationId: FinancialController_getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financial/statement\n  method: get\n  operationId: FinancialController_getStatement\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financial/rates\n  method: get\n  operationId: FinancialController_getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financial/forecast\n  method: get\n  operationId: FinancialController_getForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/list\n  method: post\n  operationId: IntegrationController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/rules/list\n  method: post\n  operationId: IntegrationController_listRules\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/deliveries/list\n  method: post\n  operationId: IntegrationController_listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hubla/agentic-access/hubla-agentic-access.yml
summary_line: 46 operations · 19 acting · 2 human-in-the-loop
tags:
- Company
- Payments
- Checkout
- Creator Economy
- Membership
- Subscriptions
- Webhooks
- Brazil
---
