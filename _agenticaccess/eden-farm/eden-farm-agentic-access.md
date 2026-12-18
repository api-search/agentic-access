---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: eden-farm-address-api-openapi.yml
  format: yaml
  label: Eden Farm Address API
  slug: eden-farm-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-address-api-openapi.yml
- filename: eden-farm-area-api-openapi.yml
  format: yaml
  label: Eden Farm Area API
  slug: eden-farm-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-area-api-openapi.yml
- filename: eden-farm-delivery-api-openapi.yml
  format: yaml
  label: Eden Farm Delivery API
  slug: eden-farm-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-delivery-api-openapi.yml
- filename: eden-farm-product-api-openapi.yml
  format: yaml
  label: Eden Farm Product API
  slug: eden-farm-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-product-api-openapi.yml
- filename: eden-farm-sales-api-openapi.yml
  format: yaml
  label: Eden Farm Sales API
  slug: eden-farm-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-sales-api-openapi.yml
- filename: eden-farm-transaction-history-api-openapi.yml
  format: yaml
  label: Eden Farm Transaction History API
  slug: eden-farm-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eden-farm/openapi/eden-farm-transaction-history-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Eden Farm Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sales/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sales/order/external_document
operation_count: 11
overview: 'Eden Farm exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Eden Farm
provider_slug: eden-farm
slug: eden-farm-agentic-access
source_filename: eden-farm-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/eden-farm-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/area/division\n  method: get\n  operationId: getAreaDivision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/address/list\n  method: get\n  operationId: getAddressList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/address/save\n\
  \  method: post\n  operationId: createAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/address/update\n  method: post\n  operationId: updateAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/product\n  method: get\n  operationId: getProductCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/product/sync\n  method: post\n  operationId: productSyncById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/delivery/get-date\n  method: get\n  operationId: getDeliveryDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delivery/get-wrt\n  method: get\n  operationId: getWrtList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transaction_history/detail/{sales_order_code}\n  method: get\n  operationId: getTransactionHistoryDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/order/external_document\n  method: post\n  operationId: postExternalDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/eden-farm/agentic-access/eden-farm-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Company
- Agriculture
- Agritech
- Supply Chain
- Food
- Grocery
- B2B
- Restaurants
- Indonesia
---
