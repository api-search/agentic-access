---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: wegift-balance-api-openapi.yml
  format: yaml
  label: Wegift Balance API
  slug: wegift-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-balance-api-openapi.yml
- filename: wegift-orders-api-openapi.yml
  format: yaml
  label: Wegift Orders API
  slug: wegift-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-orders-api-openapi.yml
- filename: wegift-products-api-openapi.yml
  format: yaml
  label: Wegift Products API
  slug: wegift-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-products-api-openapi.yml
- filename: wegift-shop-api-openapi.yml
  format: yaml
  label: Wegift Shop API
  slug: wegift-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-shop-api-openapi.yml
- filename: wegift-utility-api-openapi.yml
  format: yaml
  label: Wegift Utility API
  slug: wegift-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wegift/openapi/wegift-utility-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wegift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /order-item/{order_item_id}/fulfilment
operation_count: 13
overview: 'Wegift exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wegift
provider_slug: wegift
slug: wegift-agentic-access
source_filename: wegift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wegift-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 10\n    acting: 3\n  by_consequence:\n    read: 10\n    physical: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:ping\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:balance\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /order\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:order\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - create:order\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:order\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order/estimate\n  method: post\n  operationId: estimateOrder\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:order\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-item/{order_item_id}/fulfilment\n  method: post\n  operationId: createFulfilment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - create:fulfilment\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:product\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/{product_code}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - read:product\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/countries\n  method: get\n  operationId: listProductCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:product\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product/categories\n  method: get\n  operationId: listProductCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read:product\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shop/handoff\n  method: post\n  operationId: createShopHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write:shop\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /shop/handoff/{handoffId}\n  method: get\n  operationId: getShopHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - write:shop\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wegift/agentic-access/wegift-agentic-access.yml
summary_line: 13 operations · 3 acting
tags:
- Company
---
