---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 14
api_specs:
- filename: shopware-account-api-openapi.yml
  format: yaml
  label: Shopware Account API
  slug: shopware-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-account-api-openapi.yml
- filename: shopware-bulk-api-openapi.yml
  format: yaml
  label: Shopware Bulk API
  slug: shopware-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-bulk-api-openapi.yml
- filename: shopware-cart-api-openapi.yml
  format: yaml
  label: Shopware Cart API
  slug: shopware-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-cart-api-openapi.yml
- filename: shopware-category-api-openapi.yml
  format: yaml
  label: Shopware Category API
  slug: shopware-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-category-api-openapi.yml
- filename: shopware-checkout-api-openapi.yml
  format: yaml
  label: Shopware Checkout API
  slug: shopware-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-checkout-api-openapi.yml
- filename: shopware-customer-api-openapi.yml
  format: yaml
  label: Shopware Customer API
  slug: shopware-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-customer-api-openapi.yml
- filename: shopware-navigation-api-openapi.yml
  format: yaml
  label: Shopware Navigation API
  slug: shopware-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-navigation-api-openapi.yml
- filename: shopware-order-api-openapi.yml
  format: yaml
  label: Shopware Order API
  slug: shopware-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-order-api-openapi.yml
- filename: shopware-product-api-openapi.yml
  format: yaml
  label: Shopware Product API
  slug: shopware-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-product-api-openapi.yml
- filename: shopware-search-api-openapi.yml
  format: yaml
  label: Shopware Search API
  slug: shopware-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopware/openapi/shopware-search-api-openapi.yml
consequence_counts:
  physical: 6
  read: 14
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shopware Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /checkout/cart
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/cart/line-item
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /checkout/cart/line-item
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /checkout/cart/line-item
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/order
operation_count: 27
overview: 'Shopware exposes 27 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 7 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shopware
provider_slug: shopware
slug: shopware-agentic-access
source_filename: shopware-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/shopware-account-api-openapi.yml, openapi/shopware-bulk-api-openapi.yml, openapi/shopware-cart-api-openapi.yml,\n  openapi/shopware-category-api-openapi.yml, openapi/shopware-checkout-api-openapi.yml, openapi/shopware-customer-api-openapi.yml,\n  openapi/shopware-navigation-api-openapi.yml, openapi/shopware-order-api-openapi.yml, openapi/shopware-product-api-openapi.yml,\n  openapi/shopware-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 13\n    connected: 14\n  by_consequence:\n    write: 7\n    read: 14\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /account/login\n  method: post\n  operationId: loginCustomer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /account/logout\n  method: post\n  operationId: logoutCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /account/register\n  method: post\n  operationId: registerCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /account/order\n  method: get\n  operationId: listCustomerOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /_action/sync\n  method: post\n  operationId: syncEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /checkout/cart\n  method: get\n  operationId: getCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /checkout/cart\n  method: delete\n  operationId: deleteCart\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /checkout/cart/line-item\n  method: post\n  operationId: addLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /checkout/cart/line-item\n  method: patch\n  operationId: updateLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /checkout/cart/line-item\n  method: delete\n  operationId: removeLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /category\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /checkout/order\n  method: post\n  operationId: createOrder\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /customer\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /navigation/{activeId}/{rootId}\n  method: post\n  operationId: getNavigation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /order\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /order/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /checkout/order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /account/order\n  method: get\n  operationId: listCustomerOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n\
  - path: /product\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /product\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /product/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /product/{id}\n  method: patch\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /product/{id}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - write:all\n- path: /search/product\n  method: post\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /product/{productId}\n  method: get\n  operationId: getStoreProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /search/product\n  method: post\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n- path: /search\n  method: post\n  operationId: searchStore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - write:all\n"
source_yaml_url: https://artifacts.apis.io/shopware/agentic-access/shopware-agentic-access.yml
summary_line: 27 operations · 13 acting
tags:
- E-Commerce
- Open Source
- Headless Commerce
- B2B
- Consumer
- REST
- OAuth
- Authentication
---
