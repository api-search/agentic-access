---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: pedidos-ya-authentication-api-openapi.yml
  format: yaml
  label: PedidosYa Authentication API
  slug: pedidos-ya-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-authentication-api-openapi.yml
- filename: pedidos-ya-catalog-api-openapi.yml
  format: yaml
  label: PedidosYa Catalog API
  slug: pedidos-ya-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-catalog-api-openapi.yml
- filename: pedidos-ya-category-api-openapi.yml
  format: yaml
  label: PedidosYa Category API
  slug: pedidos-ya-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-category-api-openapi.yml
- filename: pedidos-ya-order-api-openapi.yml
  format: yaml
  label: PedidosYa Order API
  slug: pedidos-ya-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-order-api-openapi.yml
- filename: pedidos-ya-outlet-management-api-openapi.yml
  format: yaml
  label: PedidosYa Outlet Management API
  slug: pedidos-ya-outlet-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-outlet-management-api-openapi.yml
- filename: pedidos-ya-promotion-api-openapi.yml
  format: yaml
  label: PedidosYa Promotion API
  slug: pedidos-ya-promotion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pedidos-ya/openapi/pedidos-ya-promotion-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PedidosYa Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/chains/{chain_id}/orders/{order_id}
operation_count: 14
overview: 'PedidosYa exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PedidosYa
provider_slug: pedidos-ya
slug: pedidos-ya-agentic-access
source_filename: pedidos-ya-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/pedidos-ya-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 7\n    connected: 7\n  by_consequence:\n    write: 6\n    read: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/oauth/token\n  method: post\n  operationId: generateAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/catalog\n  method: post\n  operationId: createProducts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/catalog/jobs/{job_id}\n  method: get\n  operationId: getJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/catalog\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/catalog\n  method: put\n  operationId: updateProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/catalog/export\n  method: post\n  operationId: exportProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/orders/{order_id}\n  method: get\n  operationId: getOrderWithChain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/chains/{chain_id}/orders/{order_id}\n  method: put\n  operationId: updateOrderWithChain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/orders\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/promotion\n  method: put\n  operationId: updatePromotion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chains/{chain_id}/promotion/jobs/{job_id}\n  method: get\n  operationId: getPromotionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/status\n  method: get\n  operationId: getVendorStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/chains/{chain_id}/vendors/{vendor_id}/status\n  method: put\n  operationId: updateVendorStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pedidos-ya/agentic-access/pedidos-ya-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Company
- Food Delivery
- Quick Commerce
- Marketplace
- Order
- Catalog
- Promotions
- Latin America
---
