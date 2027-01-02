---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 9
api_specs:
- filename: synchronity-app-auth-api-openapi.yml
  format: yaml
  label: Synchronity Auth API
  slug: synchronity-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-auth-api-openapi.yml
- filename: synchronity-app-cart-api-openapi.yml
  format: yaml
  label: Synchronity Cart API
  slug: synchronity-app-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-cart-api-openapi.yml
- filename: synchronity-app-checkout-api-openapi.yml
  format: yaml
  label: Synchronity Checkout API
  slug: synchronity-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-checkout-api-openapi.yml
- filename: synchronity-app-discovery-api-openapi.yml
  format: yaml
  label: Synchronity Discovery API
  slug: synchronity-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-discovery-api-openapi.yml
- filename: synchronity-app-multi-site-api-openapi.yml
  format: yaml
  label: Synchronity Multi Site API
  slug: synchronity-app-multi-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-multi-site-api-openapi.yml
- filename: synchronity-app-payments-api-openapi.yml
  format: yaml
  label: Synchronity Payments API
  slug: synchronity-app-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-payments-api-openapi.yml
- filename: synchronity-app-products-api-openapi.yml
  format: yaml
  label: Synchronity Products API
  slug: synchronity-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchronity-app/openapi/synchronity-app-products-api-openapi.yml
consequence_counts:
  physical: 3
  read: 9
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Synchronity Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/sites/{site_id}/cart/{cart_id}/shipping-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sites/{site_id}/cart/{cart_id}/shipping-option
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sites/{site_id}/checkout
operation_count: 23
overview: 'Synchronity exposes 23 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 11 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Synchronity
provider_slug: synchronity-app
slug: synchronity-app-agentic-access
source_filename: synchronity-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/synchronity-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 14\n    connected: 9\n  by_consequence:\n    write: 11\n    read: 9\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth/agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/delegate\n  method: post\n  operationId: initiateOAuthDeviceFlow\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/delegate/status\n  method: get\n  operationId: getDelegationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/delegate/otp/verify\n  method: post\n  operationId: submitDelegationOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/token/refresh\n  method: post\n  operationId: refreshAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites\n  method: get\n  operationId: listSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/manifest\n  method: get\n  operationId: getSiteManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/products/{product_id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/products/{product_id}/notify-restock\n  method: post\n  operationId: requestBackInStock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/compare\n  method: post\n  operationId: compareProductsAcrossSites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart\n  method: post\n  operationId: createCart\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}\n  method: get\n  operationId: getCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/cart/{cart_id}/items\n  method: post\n  operationId: addCartItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}/items/{item_id}\n  method: put\n  operationId: setCartItemQuantity\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}/items/{item_id}\n  method: delete\n  operationId: removeCartItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}/coupon\n  method: post\n  operationId: applyCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}/shipping-address\n\
  \  method: put\n  operationId: setCartShippingAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/cart/{cart_id}/shipping-option\n  method: post\n  operationId: selectCartShippingOption\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/checkout\n  method: post\n  operationId: executeCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sites/{site_id}/orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/orders/{order_id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sites/{site_id}/orders/{order_id}/payment/status\n  method: get\n  operationId: getPaymentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/synchronity-app/agentic-access/synchronity-app-agentic-access.yml
summary_line: 23 operations · 14 acting
tags:
- Commerce Infrastructure
- AI Assistant
- Storefront Integration
- Identity Tokens
- Human Delegation
- Unified Gateway
---
