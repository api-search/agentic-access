---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: kompy-io-account-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Account API
  slug: kompy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-account-api-openapi.yml
- filename: kompy-io-categories-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Categories API
  slug: kompy-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-categories-api-openapi.yml
- filename: kompy-io-history-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy History API
  slug: kompy-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-history-api-openapi.yml
- filename: kompy-io-offers-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Offers API
  slug: kompy-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-offers-api-openapi.yml
- filename: kompy-io-products-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Products API
  slug: kompy-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-products-api-openapi.yml
- filename: kompy-io-reviews-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Reviews API
  slug: kompy-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-reviews-api-openapi.yml
- filename: kompy-io-search-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Search API
  slug: kompy-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-search-api-openapi.yml
- filename: kompy-io-sellers-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy Sellers API
  slug: kompy-io-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-sellers-api-openapi.yml
- filename: kompy-io-system-api-openapi.yml
  format: yaml
  label: Walmart MCP Server by Kompy System API
  slug: kompy-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kompy-io/openapi/kompy-io-system-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Walmart MCP Server by Kompy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Walmart MCP Server by Kompy exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Walmart MCP Server by Kompy
provider_slug: kompy-io
slug: kompy-io-agentic-access
source_filename: kompy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/kompy-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cached/products\n  method: get\n  operationId: queryProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cached/products/count\n  method: get\n  operationId: countProducts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/barcode/{code}\n  method: get\n  operationId: barcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/brand-page\n  method: get\n  operationId: brand_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/browse\n  method: get\n  operationId: browse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /walmart/content-page\n  method: get\n  operationId: content_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/department\n  method: get\n  operationId: department\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/departments\n  method: get\n  operationId: departments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/history/offers\n  method: get\n  operationId: getHistoryOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/history/product\n  method: get\n  operationId: getHistoryProduct\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/product/{id}\n  method: get\n  operationId: product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/reviews/{id}\n  method: get\n  operationId: reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/sales-estimation/{id}\n  method: get\n  operationId: getSalesEstimation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-catalog/{id}\n\
  \  method: get\n  operationId: seller_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-featured-products/{id}\n  method: get\n  operationId: seller_featured_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-offers/b2b/{id}\n  method: get\n  operationId: seller_offers_b2b\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-offers/b2c/{id}\n  method: get\n  operationId: seller_offers_b2c\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-page/{id}\n  method: get\n  operationId: seller_page\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /walmart/seller-statistics/{id}\n  method: get\n  operationId: getSellerStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kompy-io/agentic-access/kompy-io-agentic-access.yml
summary_line: 22 operations
tags:
- Company
- Walmart
- Data
- MCP
---
