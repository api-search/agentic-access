---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 6
api_specs:
- filename: goodshelf-carts-api-openapi.yml
  format: yaml
  label: Goodshelf Carts API
  slug: goodshelf-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-carts-api-openapi.yml
- filename: goodshelf-catalog-api-openapi.yml
  format: yaml
  label: Goodshelf Catalog API
  slug: goodshelf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-catalog-api-openapi.yml
- filename: goodshelf-checkout-sessions-api-openapi.yml
  format: yaml
  label: Goodshelf Checkout Sessions API
  slug: goodshelf-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-checkout-sessions-api-openapi.yml
- filename: goodshelf-orders-api-openapi.yml
  format: yaml
  label: Goodshelf Orders API
  slug: goodshelf-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goodshelf/openapi/goodshelf-orders-api-openapi.yml
consequence_counts:
  physical: 4
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Goodshelf Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /checkout-sessions/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-sessions/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-sessions/{id}/complete
operation_count: 13
overview: 'Goodshelf exposes 13 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 3 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Goodshelf
provider_slug: goodshelf
slug: goodshelf-agentic-access
source_filename: goodshelf-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/goodshelf-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 7\n    connected: 6\n  by_consequence:\n    physical: 4\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /checkout-sessions\n  method: post\n  operationId: create_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-sessions/{id}\n  method: get\n\
  \  operationId: get_checkout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout-sessions/{id}\n  method: put\n  operationId: update_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout-sessions/{id}/complete\n  method: post\n  operationId: complete_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /checkout-sessions/{id}/cancel\n  method: post\n  operationId: cancel_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carts\n  method: post\n  operationId: create_cart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carts/{id}\n  method: get\n  operationId: get_cart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carts/{id}\n  method:\
  \ put\n  operationId: update_cart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /carts/{id}/cancel\n  method: post\n  operationId: cancel_cart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/search\n  method: post\n  operationId: search_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/lookup\n  method: post\n  operationId: lookup_catalog\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/product\n  method: post\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/goodshelf/agentic-access/goodshelf-agentic-access.yml
summary_line: 13 operations · 7 acting
tags:
- Company
- E-Commerce
- Retail
- Shopping
- AI Agents
- Agentic Commerce
- Product Recommendations
- Universal Commerce Protocol
---
