---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: agtmart-io-cart-api-openapi.yml
  format: yaml
  label: agtmart Cart API
  slug: agtmart-io-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-cart-api-openapi.yml
- filename: agtmart-io-checkout-api-openapi.yml
  format: yaml
  label: agtmart Checkout API
  slug: agtmart-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-checkout-api-openapi.yml
- filename: agtmart-io-payment-methods-api-openapi.yml
  format: yaml
  label: agtmart Payment Methods API
  slug: agtmart-io-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-payment-methods-api-openapi.yml
- filename: agtmart-io-products-api-openapi.yml
  format: yaml
  label: agtmart Products API
  slug: agtmart-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-products-api-openapi.yml
- filename: agtmart-io-survey-api-openapi.yml
  format: yaml
  label: agtmart Survey API
  slug: agtmart-io-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agtmart-io/openapi/agtmart-io-survey-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: agtmart Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/x402
operation_count: 12
overview: 'agtmart exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: agtmart
provider_slug: agtmart-io
slug: agtmart-io-agentic-access
source_filename: agtmart-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/agtmart-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    write: 4\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cart\n  method:\
  \ post\n  operationId: createCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{cart_id}\n  method: get\n  operationId: getCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cart/{cart_id}/items\n  method: post\n  operationId: addToCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cart/{cart_id}/items/{line_id}\n  method: delete\n  operationId: removeFromCart\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout\n  method: post\n  operationId: checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payment-methods\n  method: get\n  operationId: listPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout/confirm\n  method: post\n  operationId: confirmCryptoPayment\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout/x402\n  method: post\n  operationId: checkoutX402\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/survey\n  method: get\n  operationId: getSurvey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/survey\n  method: post\n  operationId: submitSurvey\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/agtmart-io/agentic-access/agtmart-io-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Company
- Agentic Commerce
- E-Commerce
- Sandbox
- MCP
- A2A
- Surveys
- x402
- Payments
- Research
---
