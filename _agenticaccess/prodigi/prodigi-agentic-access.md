---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: prodigi-orders-api-openapi.yml
  format: yaml
  label: Prodigi Orders API
  slug: prodigi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-orders-api-openapi.yml
- filename: prodigi-products-api-openapi.yml
  format: yaml
  label: Prodigi Products API
  slug: prodigi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-products-api-openapi.yml
- filename: prodigi-quotes-api-openapi.yml
  format: yaml
  label: Prodigi Quotes API
  slug: prodigi-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-quotes-api-openapi.yml
- filename: prodigi-assets-api-openapi.yml
  format: yaml
  label: Prodigi Assets API
  slug: prodigi-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-assets-api-openapi.yml
- filename: prodigi-billing-api-openapi.yml
  format: yaml
  label: Prodigi Billing API
  slug: prodigi-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-billing-api-openapi.yml
- filename: prodigi-catalogue-api-openapi.yml
  format: yaml
  label: Prodigi Catalogue API
  slug: prodigi-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-catalogue-api-openapi.yml
- filename: prodigi-configuration-api-openapi.yml
  format: yaml
  label: Prodigi Configuration API
  slug: prodigi-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-configuration-api-openapi.yml
- filename: prodigi-sales-channels-api-openapi.yml
  format: yaml
  label: Prodigi Sales Channels API
  slug: prodigi-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-sales-channels-api-openapi.yml
- filename: prodigi-shipments-api-openapi.yml
  format: yaml
  label: Prodigi Shipments API
  slug: prodigi-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-shipments-api-openapi.yml
- filename: prodigi-webhooks-api-openapi.yml
  format: yaml
  label: Prodigi Webhooks API
  slug: prodigi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodigi/openapi/prodigi-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prodigi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{orderId}/actions/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{orderId}/actions/updateMetadata
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{orderId}/actions/updateRecipient
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{orderId}/actions/updateShippingMethod
operation_count: 10
overview: 'Prodigi exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prodigi
provider_slug: prodigi
slug: prodigi-agentic-access
source_filename: prodigi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/prodigi-orders-api-openapi.yml, openapi/prodigi-products-api-openapi.yml, openapi/prodigi-quotes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    physical: 5\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}/actions\n  method: get\n  operationId: getOrderActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}/actions/cancel\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}/actions/updateShippingMethod\n  method: post\n  operationId: updateShippingMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}/actions/updateRecipient\n  method: post\n  operationId: updateRecipient\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}/actions/updateMetadata\n\
  \  method: post\n  operationId: updateMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{sku}\n  method: get\n  operationId: getProductDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prodigi/agentic-access/prodigi-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Print on Demand
- Printing
- Dropshipping
- Fulfillment
- E-Commerce
---
