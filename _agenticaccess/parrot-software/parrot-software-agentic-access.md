---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: parrot-software-endpoints-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints API
  slug: parrot-software-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-api-openapi.yml
- filename: parrot-software-endpoints-discounts-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Discounts API
  slug: parrot-software-endpoints-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-discounts-api-openapi.yml
- filename: parrot-software-endpoints-inventory-management-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Inventory Management API
  slug: parrot-software-endpoints-inventory-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-inventory-management-api-openapi.yml
- filename: parrot-software-endpoints-orders-api-openapi.yml
  format: yaml
  label: Parrot Software Endpoints/Orders API
  slug: parrot-software-endpoints-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrot-software/openapi/parrot-software-endpoints-orders-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Parrot Software Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Parrot Software exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parrot Software
provider_slug: parrot-software
slug: parrot-software-agentic-access
source_filename: parrot-software-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/parrot-software-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cashier-sessions/\n  method: get\n  operationId: listCashierSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store-users/\n  method: get\n  operationId: listStoreUsers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order-invoices\n  method: get\n  operationId: listOrderInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/order-items\n  method: get\n  operationId: listOrderItemsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/product-types\n  method: get\n  operationId: listProductTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discount-usages\n  method: get\n  operationId: listDiscountUsages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/discounts\n  method: get\n  operationId: listDiscounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supply-events\n  method: get\n  operationId: listSupplyEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order-items\n  method: get\n  operationId: listOrderItemsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stores\n  method: get\n  operationId: listAllStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order-payments\n  method: get\n  operationId: listOrderPayments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppliers\n  method: get\n  operationId: listSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplies\n  method: get\n  operationId: listSupplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/parrot-software/agentic-access/parrot-software-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Point-of-Sale
- Restaurant
- Hospitality
- Inventory
- Payments
- Mexico
- Order
---
