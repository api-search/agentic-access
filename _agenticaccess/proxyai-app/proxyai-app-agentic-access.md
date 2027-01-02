---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: proxyai-app-checkout-sessions-api-openapi.yml
  format: yaml
  label: ProxyAI Checkout Sessions API
  slug: proxyai-app-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-checkout-sessions-api-openapi.yml
- filename: proxyai-app-products-api-openapi.yml
  format: yaml
  label: ProxyAI Products API
  slug: proxyai-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-products-api-openapi.yml
- filename: proxyai-app-proxyai-api-and-product-checkout-payments-api-openapi.yml
  format: yaml
  label: ProxyAI ProxyAI API And Product Checkout Payments API
  slug: proxyai-app-proxyai-api-and-product-checkout-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyai-app/openapi/proxyai-app-proxyai-api-and-product-checkout-payments-api-openapi.yml
consequence_counts:
  physical: 5
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProxyAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout_sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout_sessions/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout_sessions/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout_sessions/{id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout_sessions/{id}/pay
operation_count: 8
overview: 'ProxyAI exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProxyAI
provider_slug: proxyai-app
slug: proxyai-app-agentic-access
source_filename: proxyai-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/proxyai-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 3\n    acting: 5\n  by_consequence:\n    read: 3\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/products\n  method: get\n  operationId: listPublicProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout_sessions\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout_sessions/{id}\n  method: get\n  operationId: getCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout_sessions/{id}\n  method: post\n  operationId: updateCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout_sessions/{id}/complete\n  method: post\n  operationId: completeCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout_sessions/{id}/cancel\n  method: post\n  operationId: cancelCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1\n  method: get\n  operationId: purchaseProductBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout_sessions/{id}/pay\n  method: post\n  operationId: payCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/proxyai-app/agentic-access/proxyai-app-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Multi-Channel
- Software-as-a-Service
---
