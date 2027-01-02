---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: pinch-app-com-account-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Account API
  slug: pinch-app-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-account-api-openapi.yml
- filename: pinch-app-com-basket-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Basket API
  slug: pinch-app-com-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-basket-api-openapi.yml
- filename: pinch-app-com-categories-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Categories API
  slug: pinch-app-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-categories-api-openapi.yml
- filename: pinch-app-com-compare-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Compare API
  slug: pinch-app-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-compare-api-openapi.yml
- filename: pinch-app-com-health-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Health API
  slug: pinch-app-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-health-api-openapi.yml
- filename: pinch-app-com-products-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Products API
  slug: pinch-app-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-products-api-openapi.yml
- filename: pinch-app-com-register-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Register API
  slug: pinch-app-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-register-api-openapi.yml
- filename: pinch-app-com-retailers-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Retailers API
  slug: pinch-app-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-retailers-api-openapi.yml
- filename: pinch-app-com-specials-api-openapi.yml
  format: yaml
  label: Pinch Pty Ltd Specials API
  slug: pinch-app-com-specials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch-app-com/openapi/pinch-app-com-specials-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Pinch Pty Ltd Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /register/verify
operation_count: 14
overview: 'Pinch Pty Ltd exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pinch Pty Ltd
provider_slug: pinch-app-com
slug: pinch-app-com-agentic-access
source_filename: pinch-app-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pinch-app-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: registerApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /register/verify\n  method: post\n  operationId: verifyRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /products/search\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/price-history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /specials\n  method: get\n  operationId: getSpecials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/{barcode}\n  method: get\n  operationId: comparePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers\n  method: get\n  operationId: getRetailers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method:\
  \ get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /basket/compare\n  method: post\n  operationId: batchSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /basket/save\n  method: post\n  operationId: saveBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /basket/{id}\n  method: get\n  operationId: getBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pinch-app-com/agentic-access/pinch-app-com-agentic-access.yml
summary_line: 14 operations · 4 acting · 1 human-in-the-loop
tags:
- Grocery
- Price Comparison
- Australia
- Mobile App
- Consumer
---
