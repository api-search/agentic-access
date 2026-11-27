---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 45
api_specs:
- filename: checkoutpage-com-account-api-openapi.yml
  format: yaml
  label: Checkout Page Account API
  slug: checkoutpage-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-account-api-openapi.yml
- filename: checkoutpage-com-checkout-pages-api-openapi.yml
  format: yaml
  label: Checkout Page Checkout Pages API
  slug: checkoutpage-com-checkout-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-checkout-pages-api-openapi.yml
- filename: checkoutpage-com-coupons-api-openapi.yml
  format: yaml
  label: Checkout Page Coupons API
  slug: checkoutpage-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-coupons-api-openapi.yml
- filename: checkoutpage-com-customers-api-openapi.yml
  format: yaml
  label: Checkout Page Customers API
  slug: checkoutpage-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-customers-api-openapi.yml
- filename: checkoutpage-com-events-api-openapi.yml
  format: yaml
  label: Checkout Page Events API
  slug: checkoutpage-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-events-api-openapi.yml
- filename: checkoutpage-com-files-api-openapi.yml
  format: yaml
  label: Checkout Page Files API
  slug: checkoutpage-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-files-api-openapi.yml
- filename: checkoutpage-com-forms-api-openapi.yml
  format: yaml
  label: Checkout Page Forms API
  slug: checkoutpage-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-forms-api-openapi.yml
- filename: checkoutpage-com-invoices-api-openapi.yml
  format: yaml
  label: Checkout Page Invoices API
  slug: checkoutpage-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-invoices-api-openapi.yml
- filename: checkoutpage-com-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Payments API
  slug: checkoutpage-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-payments-api-openapi.yml
- filename: checkoutpage-com-products-api-openapi.yml
  format: yaml
  label: Checkout Page Products API
  slug: checkoutpage-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-products-api-openapi.yml
- filename: checkoutpage-com-subscription-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Subscription Payments API
  slug: checkoutpage-com-subscription-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscription-payments-api-openapi.yml
- filename: checkoutpage-com-subscriptions-api-openapi.yml
  format: yaml
  label: Checkout Page Subscriptions API
  slug: checkoutpage-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscriptions-api-openapi.yml
- filename: checkoutpage-com-tax-rates-api-openapi.yml
  format: yaml
  label: Checkout Page Tax Rates API
  slug: checkoutpage-com-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-tax-rates-api-openapi.yml
- filename: checkoutpage-com-themes-api-openapi.yml
  format: yaml
  label: Checkout Page Themes API
  slug: checkoutpage-com-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-themes-api-openapi.yml
- filename: checkoutpage-com-webhooks-api-openapi.yml
  format: yaml
  label: Checkout Page Webhooks API
  slug: checkoutpage-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 18
  read: 45
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Checkout Page Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout-pages/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/checkout-pages/:pageId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/checkout-pages/:pageId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout-pages/:pageId/fields
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/checkout-pages/:pageId/fields/:fieldId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/checkout-pages/:pageId/fields/:fieldId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout-pages/:pageId/order-bumps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/checkout-pages/:pageId/order-bumps/:productId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/checkout-pages/:pageId/order-bumps/:productId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout-pages/:pageId/order-bumps/reorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events/:pageId/order-bumps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/events/:pageId/order-bumps/:productId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/events/:pageId/order-bumps/:productId
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events/:pageId/order-bumps/reorder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/:id/regenerate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/:paymentId/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/products/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/products/:productId
operation_count: 100
overview: 'Checkout Page exposes 100 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 37 write, and 18 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Checkout Page
provider_slug: checkoutpage-com
slug: checkoutpage-com-agentic-access
source_filename: checkoutpage-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/checkoutpage-com-account-api-openapi.yml, openapi/checkoutpage-com-checkout-pages-api-openapi.yml,\n  openapi/checkoutpage-com-coupons-api-openapi.yml, openapi/checkoutpage-com-customers-api-openapi.yml,\n  openapi/checkoutpage-com-events-api-openapi.yml, openapi/checkoutpage-com-files-api-openapi.yml,\n  openapi/checkoutpage-com-forms-api-openapi.yml, openapi/checkoutpage-com-invoices-api-openapi.yml,\n  openapi/checkoutpage-com-payments-api-openapi.yml, openapi/checkoutpage-com-products-api-openapi.yml,\n  openapi/checkoutpage-com-subscription-payments-api-openapi.yml, openapi/checkoutpage-com-subscriptions-api-openapi.yml,\n  openapi/checkoutpage-com-tax-rates-api-openapi.yml, openapi/checkoutpage-com-themes-api-openapi.yml,\n  openapi/checkoutpage-com-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point\
  \ for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 100\n  by_action_class:\n    connected: 45\n    acting: 55\n  by_consequence:\n    read: 45\n    physical: 18\n    write: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/\n  method: get\n  operationId: account/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/\n  method: get\n  operationId: checkout-pages/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/\n  method: post\n  operationId: checkout-pages/create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId\n  method: delete\n  operationId: checkout-pages/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId\n  method: get\n  operationId: checkout-pages/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/:pageId\n  method: patch\n  operationId: checkout-pages/update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/fields\n  method: get\n  operationId: checkout-pages/fields/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/:pageId/fields\n  method: post\n  operationId: checkout-pages/fields/create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/fields/:fieldId\n  method: delete\n\
  \  operationId: checkout-pages/fields/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/fields/:fieldId\n  method: get\n  operationId: checkout-pages/fields/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/:pageId/fields/:fieldId\n  method: patch\n  operationId: checkout-pages/fields/update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/order-bumps\n  method: get\n  operationId: checkout-pages/order-bumps/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout-pages/:pageId/order-bumps\n  method: post\n  operationId: checkout-pages/order-bumps/create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/order-bumps/:productId\n  method: delete\n  operationId: checkout-pages/order-bumps/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/order-bumps/:productId\n  method: patch\n  operationId: checkout-pages/order-bumps/update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout-pages/:pageId/order-bumps/reorder\n  method: post\n  operationId: checkout-pages/order-bumps/reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/coupons/\n  method: get\n  operationId: coupons/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coupons/\n  method: post\n  operationId: coupons/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/coupons/:couponId\n  method: patch\n  operationId: coupons/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/\n  method: get\n  operationId: customers/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/:customerId\n  method: get\n  operationId: customers/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/:customerId\n  method: patch\n  operationId: customers/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/\n  method: get\n  operationId: bookings/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/\n  method: post\n  operationId: bookings/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/:bookingId\n  method: get\n  operationId: bookings/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/:bookingId/ticket-pdf\n  method: get\n  operationId: bookings/download-ticket-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/\n  method: get\n  operationId: events/list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/\n  method: post\n  operationId: events/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId\n  method: delete\n  operationId: events/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId\n  method: get\n  operationId: events/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/events/:pageId\n  method: patch\n  operationId: events/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/fields\n  method: get\n  operationId: events/fields/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/fields\n  method: post\n  operationId: events/fields/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/fields/:fieldId\n\
  \  method: delete\n  operationId: events/fields/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/fields/:fieldId\n  method: get\n  operationId: events/fields/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/fields/:fieldId\n  method: patch\n  operationId: events/fields/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/order-bumps\n  method: get\n\
  \  operationId: events/order-bumps/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/order-bumps\n  method: post\n  operationId: events/order-bumps/create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/order-bumps/:productId\n  method: delete\n  operationId: events/order-bumps/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/order-bumps/:productId\n  method: patch\n  operationId: events/order-bumps/update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/order-bumps/reorder\n  method: post\n  operationId: events/order-bumps/reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups\n  method: get\n \
  \ operationId: events/ticket-groups/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/ticket-groups\n  method: post\n  operationId: events/ticket-groups/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId\n  method: delete\n  operationId: events/ticket-groups/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId\n\
  \  method: get\n  operationId: events/ticket-groups/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId\n  method: patch\n  operationId: events/ticket-groups/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId/ticket-types\n  method: get\n  operationId: events/ticket-groups/ticket-types/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId/ticket-types\n  method: post\n  operationId: events/ticket-groups/ticket-types/create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId/ticket-types/:ticketTypeId\n  method: delete\n  operationId: events/ticket-groups/ticket-types/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId/ticket-types/:ticketTypeId\n  method: get\n  operationId: events/ticket-groups/ticket-types/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/events/:pageId/ticket-groups/:ticketGroupId/ticket-types/:ticketTypeId\n  method: patch\n  operationId: events/ticket-groups/ticket-types/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tickets/\n  method: get\n  operationId: tickets/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickets/:ticketId\n  method: patch\n  operationId: tickets/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/tickets/validate/:checkInCode\n  method: post\n  operationId: tickets/validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/:fileId\n  method: delete\n  operationId: files/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/:fileId/download\n  method: get\n  operationId: files/download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/upload\n  method: post\n  operationId: files/upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/\n  method: get\n  operationId: forms/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/\n  method: post\n  operationId: forms/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/:pageId\n  method: delete\n  operationId: forms/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/:pageId\n  method: get\n  operationId: forms/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/:pageId\n  method: patch\n  operationId: forms/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/:pageId/fields\n  method: get\n  operationId: forms/fields/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/:pageId/fields\n  method: post\n  operationId: forms/fields/create\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/:pageId/fields/:fieldId\n  method: delete\n  operationId: forms/fields/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/forms/:pageId/fields/:fieldId\n  method: get\n  operationId: forms/fields/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forms/:pageId/fields/:fieldId\n  method: patch\n  operationId: forms/fields/update\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/submissions/\n  method: get\n  operationId: submissions/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/submissions/:submissionId\n  method: get\n  operationId: submissions/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/submissions/:submissionId/cancel\n  method: post\n  operationId: submissions/cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/invoices/\n  method: get\n  operationId: invoices/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/:id\n  method: get\n  operationId: invoices/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/:id/regenerate\n  method: post\n  operationId: invoices/regenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/\n  method: get\n  operationId: payments/list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/:paymentId\n  method: get\n  operationId: payments/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/:paymentId/cancel\n  method: post\n  operationId: payments/cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/\n  method: get\n  operationId: products/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/\n  method: post\n\
  \  operationId: products/create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/:productId\n  method: delete\n  operationId: products/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/:productId\n  method: get\n  operationId: products/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/products/:productId\n  method: patch\n  operationId: products/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscription-payments/\n  method: get\n  operationId: subscription-payments/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscription-payments/:subscriptionPaymentId\n  method: get\n  operationId: subscription-payments/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/\n  method: get\n  operationId: subscriptions/list\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/:subscriptionId\n  method: get\n  operationId: subscriptions/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/:subscriptionId/cancel\n  method: post\n  operationId: subscriptions/cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tax-rates/\n  method: get\n  operationId: tax-rates/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tax-rates/\n  method: post\n  operationId: tax-rates/create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tax-rates/:taxRateId\n  method: delete\n  operationId: tax-rates/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tax-rates/:taxRateId\n  method: patch\n  operationId: tax-rates/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/themes/\n\
  \  method: get\n  operationId: themes/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes/\n  method: post\n  operationId: themes/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/themes/:themeId\n  method: delete\n  operationId: themes/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/themes/:themeId\n  method: get\n  operationId: themes/get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/themes/:themeId\n  method: patch\n  operationId: themes/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/\n  method: get\n  operationId: webhooks/list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/\n  method: post\n  operationId: webhooks/create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/webhooks/:webhookId\n  method: delete\n  operationId: webhooks/delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/:webhookId\n  method: get\n  operationId: webhooks/get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/:webhookId\n  method: patch\n  operationId: webhooks/update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/checkoutpage-com/agentic-access/checkoutpage-com-agentic-access.yml
summary_line: 100 operations · 55 acting
tags:
- Company
- Payments
- Checkout
- Stripe
- No-Code
- E-Commerce
- Subscription
- Event Ticketing
---
