---
acting_count: 0
action_class_counts:
  connected: 30
api_specs:
- filename: lemmebuyit-com-changes-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Changes API
  slug: lemmebuyit-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-changes-api-openapi.yml
- filename: lemmebuyit-com-promotions-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Promotions API
  slug: lemmebuyit-com-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-promotions-api-openapi.yml
- filename: lemmebuyit-com-retailers-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Retailers API
  slug: lemmebuyit-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-retailers-api-openapi.yml
- filename: lemmebuyit-com-status-api-openapi.yml
  format: yaml
  label: LemMeBuyIt Status API
  slug: lemmebuyit-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemmebuyit-com/openapi/lemmebuyit-com-status-api-openapi.yml
consequence_counts:
  read: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LemMeBuyIt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'LemMeBuyIt exposes 30 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LemMeBuyIt
provider_slug: lemmebuyit-com
slug: lemmebuyit-com-agentic-access
source_filename: lemmebuyit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lemmebuyit-com-openapi.yaml, openapi/openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 30\n  by_consequence:\n    read: 30\n  human_in_the_loop_required: 0\noperations:\n- path: /promotions\n  method: get\n  operationId: listPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promotions/{promotion_id}\n  method: get\n  operationId: getPromotion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/promotions\n\
  \  method: get\n  operationId: listRetailerPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes/head\n  method: get\n  operationId: getChangesHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/status\n  method: get\n  operationId: getRetailersStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers\n  method: get\n  operationId: listRetailers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products\n  method: get\n  operationId: findRetailerProductsCursor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/shopping/products\n  method: get\n  operationId: getRetailerShoppingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/shopping/products/{product_id}\n  method: get\n  operationId: getRetailerShoppingProductDetailsBySKU\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products/{product_id}\n  method: get\n  operationId: getRetailerProductDetailsBySKU\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /amazon/asins/{asin}/price-history\n  method: get\n  operationId: getAmazonPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products/{product_id}/price-history\n  method: get\n  operationId: getProductPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/categories\n  method: get\n  operationId: getRetailerCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promotions\n  method: get\n  operationId: listPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promotions/{promotion_id}\n  method: get\n  operationId: getPromotion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/promotions\n  method: get\n  operationId: listRetailerPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes/head\n  method: get\n\
  \  operationId: getChangesHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/status\n  method: get\n  operationId: getRetailersStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers\n  method: get\n  operationId: listRetailers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products\n  method: get\n  operationId: findRetailerProductsCursor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/shopping/products\n  method: get\n  operationId: getRetailerShoppingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/shopping/products/{product_id}\n  method: get\n  operationId: getRetailerShoppingProductDetailsBySKU\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products/{product_id}\n  method: get\n  operationId: getRetailerProductDetailsBySKU\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /amazon/asins/{asin}/price-history\n  method: get\n  operationId: getAmazonPriceHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/products/{product_id}/price-history\n  method: get\n  operationId: getProductPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retailers/{retailer_id}/categories\n  method: get\n  operationId: getRetailerCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lemmebuyit-com/agentic-access/lemmebuyit-com-agentic-access.yml
summary_line: 30 operations
tags:
- Retail
- Real-Time Data
- Product Intelligence
- AI Agents
---
