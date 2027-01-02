---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 22
api_specs:
- filename: waxelene-store-api-openapi.yml
  format: yaml
  label: Waxelene Website (WordPress REST)
  slug: waxelene-com-website-wordpress-rest
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waxelene/openapi/waxelene-store-api-openapi.yml
consequence_counts:
  physical: 6
  read: 22
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Waxelene Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /blockonomics-agentic-checkout/v1/orders/{hash}/txhash
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wc/store/v1/cart/select-shipping-rate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wc/store/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /wc/store/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /wc/store/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wc/store/v1/checkout/{id}
operation_count: 45
overview: 'Waxelene exposes 45 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 17 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Waxelene
provider_slug: waxelene
slug: waxelene-agentic-access
source_filename: waxelene-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/waxelene-store-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 22\n    acting: 23\n  by_consequence:\n    read: 22\n    physical: 6\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /blockonomics-agentic-checkout/v1/orders/{hash}\n  method: get\n  operationId: get-blockonomics-agentic-checkout-v1-orders-by-hash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blockonomics-agentic-checkout/v1/orders/{hash}/txhash\n  method: post\n  operationId: post-blockonomics-agentic-checkout-v1-orders-by-hash-txhash\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blockonomics-agentic-checkout/v1/agent\n  method: get\n  operationId: get-blockonomics-agentic-checkout-v1-agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/batch\n  method: post\n  operationId: post-wc-store-v1-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart\n  method: get\n\
  \  operationId: get-wc-store-v1-cart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/cart/add-item\n  method: post\n  operationId: post-wc-store-v1-cart-add-item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/apply-coupon\n  method: post\n  operationId: post-wc-store-v1-cart-apply-coupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/coupons\n  method: get\n  operationId:\
  \ get-wc-store-v1-cart-coupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/cart/coupons\n  method: post\n  operationId: post-wc-store-v1-cart-coupons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/coupons\n  method: delete\n  operationId: delete-wc-store-v1-cart-coupons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/coupons/{code}\n  method: get\n  operationId:\
  \ get-wc-store-v1-cart-coupons-by-code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/cart/coupons/{code}\n  method: delete\n  operationId: delete-wc-store-v1-cart-coupons-by-code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/extensions\n  method: post\n  operationId: post-wc-store-v1-cart-extensions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items\n  method:\
  \ get\n  operationId: get-wc-store-v1-cart-items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/cart/items\n  method: post\n  operationId: post-wc-store-v1-cart-items\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items\n  method: delete\n  operationId: delete-wc-store-v1-cart-items\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items/{key}\n  method: get\n  operationId:\
  \ get-wc-store-v1-cart-items-by-key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/cart/items/{key}\n  method: post\n  operationId: post-wc-store-v1-cart-items-by-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items/{key}\n  method: put\n  operationId: put-wc-store-v1-cart-items-by-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items/{key}\n  method: patch\n\
  \  operationId: patch-wc-store-v1-cart-items-by-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/items/{key}\n  method: delete\n  operationId: delete-wc-store-v1-cart-items-by-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/remove-coupon\n  method: post\n  operationId: post-wc-store-v1-cart-remove-coupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/remove-item\n  method: post\n  operationId: post-wc-store-v1-cart-remove-item\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/select-shipping-rate\n  method: post\n  operationId: post-wc-store-v1-cart-select-shipping-rate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/update-item\n  method: post\n  operationId: post-wc-store-v1-cart-update-item\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/cart/update-customer\n  method: post\n  operationId: post-wc-store-v1-cart-update-customer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/checkout\n  method: get\n  operationId: get-wc-store-v1-checkout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/checkout\n  method: post\n  operationId: post-wc-store-v1-checkout\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/checkout\n  method: put\n  operationId: put-wc-store-v1-checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/checkout\n  method: patch\n  operationId: patch-wc-store-v1-checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/checkout/{id}\n  method: post\n  operationId: post-wc-store-v1-checkout-by-id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wc/store/v1/order/{id}\n  method: get\n  operationId: get-wc-store-v1-order-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/attributes\n  method: get\n  operationId: get-wc-store-v1-products-attributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/attributes/{id}\n  method: get\n  operationId: get-wc-store-v1-products-attributes-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/attributes/{attribute_id}/terms\n  method: get\n  operationId: get-wc-store-v1-products-attributes-by-attribute-id-terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/categories\n  method: get\n  operationId: get-wc-store-v1-products-categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/categories/{id}\n  method: get\n  operationId: get-wc-store-v1-products-categories-by-id\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/brands\n  method: get\n  operationId: get-wc-store-v1-products-brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/brands/{identifier}\n  method: get\n  operationId: get-wc-store-v1-products-brands-by-identifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/collection-data\n  method: get\n  operationId: get-wc-store-v1-products-collection-data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/reviews\n  method: get\n  operationId:\
  \ get-wc-store-v1-products-reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/tags\n  method: get\n  operationId: get-wc-store-v1-products-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products\n  method: get\n  operationId: get-wc-store-v1-products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/{id}\n  method: get\n  operationId: get-wc-store-v1-products-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wc/store/v1/products/{slug}\n  method: get\n  operationId: get-wc-store-v1-products-by-slug\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/waxelene/agentic-access/waxelene-agentic-access.yml
summary_line: 45 operations · 23 acting
tags:
- Company
- Skincare
- Organic
- Consumer Products
- Personal Care
- E-Commerce
- Beauty
---
