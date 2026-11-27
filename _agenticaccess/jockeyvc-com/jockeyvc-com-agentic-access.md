---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 16
api_specs:
- filename: jockeyvc-com-address-api-openapi.yml
  format: yaml
  label: Jockey Delivery Address API
  slug: jockeyvc-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-address-api-openapi.yml
- filename: jockeyvc-com-checkout-api-openapi.yml
  format: yaml
  label: Jockey Delivery Checkout API
  slug: jockeyvc-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-checkout-api-openapi.yml
- filename: jockeyvc-com-delivery-api-openapi.yml
  format: yaml
  label: Jockey Delivery Delivery API
  slug: jockeyvc-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-delivery-api-openapi.yml
- filename: jockeyvc-com-mcp-api-openapi.yml
  format: yaml
  label: Jockey Delivery MCP API
  slug: jockeyvc-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-mcp-api-openapi.yml
- filename: jockeyvc-com-orders-api-openapi.yml
  format: yaml
  label: Jockey Delivery Orders API
  slug: jockeyvc-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-orders-api-openapi.yml
- filename: jockeyvc-com-products-api-openapi.yml
  format: yaml
  label: Jockey Delivery Products API
  slug: jockeyvc-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-products-api-openapi.yml
- filename: jockeyvc-com-search-api-openapi.yml
  format: yaml
  label: Jockey Delivery Search API
  slug: jockeyvc-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-search-api-openapi.yml
- filename: jockeyvc-com-well-known-api-openapi.yml
  format: yaml
  label: Jockey Delivery .well Known API
  slug: jockeyvc-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jockeyvc-com/openapi/jockeyvc-com-well-known-api-openapi.yml
consequence_counts:
  physical: 4
  read: 16
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jockey Delivery Agentic Access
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
  path: /api/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout/accept
operation_count: 22
overview: 'Jockey Delivery exposes 22 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 2 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jockey Delivery
provider_slug: jockeyvc-com
slug: jockeyvc-com-agentic-access
source_filename: jockeyvc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/delivery-jockeyvc-com-openapi.json, openapi/jockeyvc-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 16\n    acting: 6\n  by_consequence:\n    read: 16\n    physical: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search\n  method: get\n  operationId: searchCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{jpid}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/delivery/options\n  method: get\n  operationId: checkDeliveryOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/delivery/guarantee\n  method: get\n  operationId: checkDeliveryGuarantee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/address/suggest\n  method: get\n  operationId: suggestAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/address/reverse\n  method: get\n  operationId: reverseAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout\n  method: post\n  operationId: createOrderQuote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout/accept\n  method: post\n  operationId: confirmOrderPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{orderId}/track\n  method: get\n  operationId: trackOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp\n\
  \  method: get\n  operationId: ucpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search\n  method: get\n  operationId: searchCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{jpid}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/delivery/options\n  method: get\n\
  \  operationId: checkDeliveryOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/delivery/guarantee\n  method: get\n  operationId: checkDeliveryGuarantee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/address/suggest\n  method: get\n  operationId: suggestAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/address/reverse\n  method: get\n  operationId: reverseAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout\n  method: post\n  operationId: createOrderQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout/accept\n  method: post\n  operationId: confirmOrderPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{orderId}/track\n  method: get\n  operationId: trackOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp\n  method: get\n  operationId: ucpDiscovery\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jockeyvc-com/agentic-access/jockeyvc-com-agentic-access.yml
summary_line: 22 operations · 6 acting
tags:
- Delivery
- E-Commerce
- Local Services
- Same-Day Delivery
- San Antonio
---
