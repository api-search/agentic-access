---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 22
api_specs:
- filename: goody-brands-api-openapi.yml
  format: yaml
  label: Goody Brands API
  slug: goody-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-brands-api-openapi.yml
- filename: goody-cards-api-openapi.yml
  format: yaml
  label: Goody Cards API
  slug: goody-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-cards-api-openapi.yml
- filename: goody-collections-api-openapi.yml
  format: yaml
  label: Goody Collections API
  slug: goody-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-collections-api-openapi.yml
- filename: goody-commerce-user-payment-methods-api-openapi.yml
  format: yaml
  label: Goody Commerce User Payment Methods API
  slug: goody-commerce-user-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-commerce-user-payment-methods-api-openapi.yml
- filename: goody-me-api-openapi.yml
  format: yaml
  label: Goody Me API
  slug: goody-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-me-api-openapi.yml
- filename: goody-order-activities-api-openapi.yml
  format: yaml
  label: Goody Order Activities API
  slug: goody-order-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-order-activities-api-openapi.yml
- filename: goody-order-batches-api-openapi.yml
  format: yaml
  label: Goody Order Batches API
  slug: goody-order-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-order-batches-api-openapi.yml
- filename: goody-orders-api-openapi.yml
  format: yaml
  label: Goody Orders API
  slug: goody-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-orders-api-openapi.yml
- filename: goody-payment-methods-api-openapi.yml
  format: yaml
  label: Goody Payment Methods API
  slug: goody-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-payment-methods-api-openapi.yml
- filename: goody-products-api-openapi.yml
  format: yaml
  label: Goody Products API
  slug: goody-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-products-api-openapi.yml
- filename: goody-webhooks-api-openapi.yml
  format: yaml
  label: Goody Webhooks API
  slug: goody-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-webhooks-api-openapi.yml
- filename: goody-workspaces-api-openapi.yml
  format: yaml
  label: Goody Workspaces API
  slug: goody-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-workspaces-api-openapi.yml
- filename: goody-categories-api-openapi.yml
  format: yaml
  label: Goody Categories API
  slug: goody-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-categories-api-openapi.yml
- filename: goody-gift-templates-api-openapi.yml
  format: yaml
  label: Goody Gift Templates API
  slug: goody-gift-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-gift-templates-api-openapi.yml
- filename: goody-gifts-of-choice-api-openapi.yml
  format: yaml
  label: Goody Gifts of Choice API
  slug: goody-gifts-of-choice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-gifts-of-choice-api-openapi.yml
- filename: goody-shipping-countries-api-openapi.yml
  format: yaml
  label: Goody Shipping Countries API
  slug: goody-shipping-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goody/openapi/goody-shipping-countries-api-openapi.yml
consequence_counts:
  physical: 4
  read: 22
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Goody Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/commerce_user_payment_methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order_batches
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders/{id}/update_expiration
operation_count: 28
overview: 'Goody exposes 28 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 2 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Goody
provider_slug: goody
slug: goody-agentic-access
source_filename: goody-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/goody-brands-api-openapi.yml, openapi/goody-cards-api-openapi.yml, openapi/goody-categories-api-openapi.yml,\n  openapi/goody-collections-api-openapi.yml, openapi/goody-commerce-user-payment-methods-api-openapi.yml,\n  openapi/goody-gift-templates-api-openapi.yml, openapi/goody-gifts-of-choice-api-openapi.yml,\n  openapi/goody-me-api-openapi.yml, openapi/goody-order-activities-api-openapi.yml, openapi/goody-order-batches-api-openapi.yml,\n  openapi/goody-orders-api-openapi.yml, openapi/goody-payment-methods-api-openapi.yml, openapi/goody-products-api-openapi.yml,\n  openapi/goody-shipping-countries-api-openapi.yml, openapi/goody-webhooks-api-openapi.yml,\n  openapi/goody-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See\
  \ research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 22\n    acting: 6\n  by_consequence:\n    read: 22\n    physical: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/brands\n  method: get\n  operationId: getV1Brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards\n  method: get\n  operationId: getV1Cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: get\n  operationId: getV1Categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: get\n  operationId: getV1Collections\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections/{id}\n  method: get\n  operationId: getV1CollectionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commerce_user_payment_methods\n  method: post\n  operationId: postV1CommerceUserPaymentMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gift_templates\n  method: get\n  operationId: getV1GiftTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gift_templates/{id}\n\
  \  method: get\n  operationId: getV1GiftTemplatesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gifts_of_choice\n  method: get\n  operationId: getV1GiftsOfChoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_activities\n  method: get\n  operationId: getV1OrderActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_batches\n  method: post\n  operationId: postV1OrderBatches\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/order_batches\n  method: get\n  operationId: getV1OrderBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_batches/{id}/orders\n  method: get\n  operationId: getV1OrderBatchesByIdOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_batches/price\n  method: post\n  operationId: postV1OrderBatchesPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_batches/{id}/recipients\n\
  \  method: get\n  operationId: getV1OrderBatchesByIdRecipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order_batches/{id}\n  method: get\n  operationId: getV1OrderBatchesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}/cancel\n  method: post\n  operationId: postV1OrdersByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orders\n  method: get\n  operationId: getV1Orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}\n  method: get\n  operationId: getV1OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}/update_expiration\n  method: post\n  operationId: postV1OrdersByIdUpdateExpiration\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment_methods\n  method: get\n  operationId: getV1PaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId:\
  \ getV1Products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{id}\n  method: get\n  operationId: getV1ProductsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipping_countries\n  method: get\n  operationId: getV1ShippingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method:\
  \ delete\n  operationId: deleteV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces\n  method: get\n  operationId: getV1Workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/goody/agentic-access/goody-agentic-access.yml
summary_line: 28 operations · 6 acting
tags:
- Company
- Retail
- Gifting
- Gift Cards
- E-Commerce
- Commerce
- Payments
- MCP
- Webhook
- Rewards
---
