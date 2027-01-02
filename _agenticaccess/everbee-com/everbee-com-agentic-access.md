---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: everbee-com-keywords-api-openapi.yml
  format: yaml
  label: EverBee Keywords API
  slug: everbee-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-keywords-api-openapi.yml
- filename: everbee-com-listings-api-openapi.yml
  format: yaml
  label: EverBee Listings API
  slug: everbee-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-listings-api-openapi.yml
- filename: everbee-com-product-ideas-api-openapi.yml
  format: yaml
  label: EverBee Product Ideas API
  slug: everbee-com-product-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-product-ideas-api-openapi.yml
- filename: everbee-com-shops-api-openapi.yml
  format: yaml
  label: EverBee Shops API
  slug: everbee-com-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everbee-com/openapi/everbee-com-shops-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EverBee Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'EverBee exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EverBee
provider_slug: everbee-com
slug: everbee-com-agentic-access
source_filename: everbee-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/everbee-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/listings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shops/{shop_name}/listings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shops\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shops/{shop_name}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keywords\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keywords/{keyword}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product_ideas/{product_idea}\n  method: get\n  operationId: validateProductIdea\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/niches\n  method: get\n  operationId: discoverNiches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shops/{shop_name}/reviews\n  method: get\n  operationId: getShopReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shops/{shop_name}/price_breakdown\n  method: get\n  operationId: getShopPriceBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keywords/suggestions\n  method: get\n  operationId: getKeywordSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keywords/analyze\n  method: post\n  operationId: analyzeKeywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/everbee-com/agentic-access/everbee-com-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- SaaS
- E-commerce
- Analytics
- Etsy
- Product Research
---
