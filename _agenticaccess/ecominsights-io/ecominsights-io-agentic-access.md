---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: ecominsights-io-brands-api-openapi.yml
  format: yaml
  label: Ecominsights Brands API
  slug: ecominsights-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-brands-api-openapi.yml
- filename: ecominsights-io-categories-api-openapi.yml
  format: yaml
  label: Ecominsights Categories API
  slug: ecominsights-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-categories-api-openapi.yml
- filename: ecominsights-io-keywords-api-openapi.yml
  format: yaml
  label: Ecominsights Keywords API
  slug: ecominsights-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-keywords-api-openapi.yml
- filename: ecominsights-io-me-api-openapi.yml
  format: yaml
  label: Ecominsights Me API
  slug: ecominsights-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-me-api-openapi.yml
- filename: ecominsights-io-products-api-openapi.yml
  format: yaml
  label: Ecominsights Products API
  slug: ecominsights-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-products-api-openapi.yml
- filename: ecominsights-io-sellers-api-openapi.yml
  format: yaml
  label: Ecominsights Sellers API
  slug: ecominsights-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-sellers-api-openapi.yml
- filename: ecominsights-io-usage-api-openapi.yml
  format: yaml
  label: Ecominsights Usage API
  slug: ecominsights-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecominsights-io/openapi/ecominsights-io-usage-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ecominsights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Ecominsights exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ecominsights
provider_slug: ecominsights-io
slug: ecominsights-io-agentic-access
source_filename: ecominsights-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ecominsights-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /products/{asin}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{asin}/history\n  method: get\n  operationId: getProductHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search\n  method: get\n  operationId:\
  \ searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brand}/history\n  method: get\n  operationId: getBrandHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sellers/{seller}\n  method: get\n  operationId: getSeller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sellers/{seller}/history\n  method: get\n  operationId: getSellerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /keywords/{keyword}\n  method: get\n  operationId: getKeyword\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{category}/top-products\n  method: get\n  operationId: getCategoryTopProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ecominsights-io/agentic-access/ecominsights-io-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Amazon
- E-Commerce
- Market Intelligence
- Analytics
- Keyword Research
- MCP
- Sellers
---
