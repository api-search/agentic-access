---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: lycatra-com-cart-api-openapi.yml
  format: yaml
  label: Lycatra Cart API
  slug: lycatra-com-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-cart-api-openapi.yml
- filename: lycatra-com-carts-api-openapi.yml
  format: yaml
  label: Lycatra Carts API
  slug: lycatra-com-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-carts-api-openapi.yml
- filename: lycatra-com-categories-api-openapi.yml
  format: yaml
  label: Lycatra Categories API
  slug: lycatra-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-categories-api-openapi.yml
- filename: lycatra-com-products-api-openapi.yml
  format: yaml
  label: Lycatra Products API
  slug: lycatra-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-products-api-openapi.yml
- filename: lycatra-com-requests-api-openapi.yml
  format: yaml
  label: Lycatra Requests API
  slug: lycatra-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-requests-api-openapi.yml
- filename: lycatra-com-shops-api-openapi.yml
  format: yaml
  label: Lycatra Shops API
  slug: lycatra-com-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lycatra-com/openapi/lycatra-com-shops-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lycatra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /carts
operation_count: 10
overview: 'Lycatra exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lycatra
provider_slug: lycatra-com
slug: lycatra-com-agentic-access
source_filename: lycatra-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/lycatra-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method:\
  \ get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}/filters\n  method: get\n  operationId: getCategoryFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shops/{slug}\n  method: get\n  operationId: getShop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shops/{slug}/offers\n  method: get\n  operationId: listShopOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart\n  method: get\n  operationId: prepareCartFromQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /carts\n  method: post\n  operationId: prepareCart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests\n  method: post\n  operationId: requestProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}\n  method: get\n  operationId: getProductRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lycatra-com/agentic-access/lycatra-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- Film
- Rentals
- Equipment
- Swiss
---
