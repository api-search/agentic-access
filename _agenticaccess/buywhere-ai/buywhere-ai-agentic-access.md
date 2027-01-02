---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: buywhere-ai-auth-api-openapi.yml
  format: yaml
  label: BuyWhere Auth API
  slug: buywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-auth-api-openapi.yml
- filename: buywhere-ai-categories-api-openapi.yml
  format: yaml
  label: BuyWhere Categories API
  slug: buywhere-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-categories-api-openapi.yml
- filename: buywhere-ai-featured-api-openapi.yml
  format: yaml
  label: BuyWhere Featured API
  slug: buywhere-ai-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-featured-api-openapi.yml
- filename: buywhere-ai-products-api-openapi.yml
  format: yaml
  label: BuyWhere Products API
  slug: buywhere-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-products-api-openapi.yml
- filename: buywhere-ai-usage-api-openapi.yml
  format: yaml
  label: BuyWhere Usage API
  slug: buywhere-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-usage-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BuyWhere Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'BuyWhere exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BuyWhere
provider_slug: buywhere-ai
slug: buywhere-ai-agentic-access
source_filename: buywhere-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/buywhere-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 1\n    connected: 11\n  by_consequence:\n    write: 1\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/search\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/price-history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/counters\n  method: get\n  operationId: getUsageCounters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/deals\n  method: get\n  operationId: getDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /featured\n  method: get\n  operationId: getFeatured\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/compare\n  method:\
  \ get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/prices\n  method: get\n  operationId: getProductPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}/similar\n  method: get\n  operationId: findSimilarProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}\n  method: get\n  operationId: getCategoryProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/buywhere-ai/agentic-access/buywhere-ai-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Company
- Product Catalog
- E-Commerce
- Price Comparison
- Shopping Agents
- MCP
- Singapore
- Retail
---
