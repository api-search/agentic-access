---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 38
api_specs:
- filename: productdatamcp-com-aliexpress-api-openapi.yml
  format: yaml
  label: Product Data MCP Aliexpress API
  slug: productdatamcp-com-aliexpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-aliexpress-api-openapi.yml
- filename: productdatamcp-com-amazon-api-openapi.yml
  format: yaml
  label: Product Data MCP Amazon API
  slug: productdatamcp-com-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-amazon-api-openapi.yml
- filename: productdatamcp-com-etsy-api-openapi.yml
  format: yaml
  label: Product Data MCP Etsy API
  slug: productdatamcp-com-etsy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-etsy-api-openapi.yml
- filename: productdatamcp-com-feedback-api-openapi.yml
  format: yaml
  label: Product Data MCP Feedback API
  slug: productdatamcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-feedback-api-openapi.yml
- filename: productdatamcp-com-games-api-openapi.yml
  format: yaml
  label: Product Data MCP Games API
  slug: productdatamcp-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-games-api-openapi.yml
- filename: productdatamcp-com-gumtree-api-openapi.yml
  format: yaml
  label: Product Data MCP Gumtree API
  slug: productdatamcp-com-gumtree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-gumtree-api-openapi.yml
- filename: productdatamcp-com-hm-api-openapi.yml
  format: yaml
  label: Product Data MCP Hm API
  slug: productdatamcp-com-hm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-hm-api-openapi.yml
- filename: productdatamcp-com-klarna-api-openapi.yml
  format: yaml
  label: Product Data MCP Klarna API
  slug: productdatamcp-com-klarna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-klarna-api-openapi.yml
- filename: productdatamcp-com-products-api-openapi.yml
  format: yaml
  label: Product Data MCP Products API
  slug: productdatamcp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-products-api-openapi.yml
- filename: productdatamcp-com-recalls-api-openapi.yml
  format: yaml
  label: Product Data MCP Recalls API
  slug: productdatamcp-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-recalls-api-openapi.yml
- filename: productdatamcp-com-sephora-api-openapi.yml
  format: yaml
  label: Product Data MCP Sephora API
  slug: productdatamcp-com-sephora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-sephora-api-openapi.yml
- filename: productdatamcp-com-target-api-openapi.yml
  format: yaml
  label: Product Data MCP Target API
  slug: productdatamcp-com-target-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-target-api-openapi.yml
- filename: productdatamcp-com-walmart-api-openapi.yml
  format: yaml
  label: Product Data MCP Walmart API
  slug: productdatamcp-com-walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productdatamcp-com/openapi/productdatamcp-com-walmart-api-openapi.yml
consequence_counts:
  physical: 1
  read: 38
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Product Data MCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback_send
operation_count: 72
overview: 'Product Data MCP exposes 72 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 33 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Product Data MCP
provider_slug: productdatamcp-com
slug: productdatamcp-com-agentic-access
source_filename: productdatamcp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/productdatamcp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 38\n    acting: 34\n  by_consequence:\n    read: 38\n    write: 33\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/aliexpress_reviews\n  method: get\n  operationId: aliexpress_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aliexpress_reviews\n  method: post\n  operationId: aliexpress_reviews_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/aliexpress_search\n  method: get\n  operationId: aliexpress_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aliexpress_search\n  method: post\n  operationId: aliexpress_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/amazon_bestsellers\n  method: get\n  operationId: amazon_bestsellers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/amazon_bestsellers\n\
  \  method: post\n  operationId: amazon_bestsellers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/amazon_search_volume\n  method: get\n  operationId: amazon_search_volume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/amazon_search_volume\n  method: post\n  operationId: amazon_search_volume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/etsy_product\n  method: get\n  operationId: etsy_product\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/etsy_product\n  method: post\n  operationId: etsy_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/etsy_reviews\n  method: get\n  operationId: etsy_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/etsy_reviews\n  method: post\n  operationId: etsy_reviews_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/etsy_search\n  method: get\n  operationId: etsy_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/etsy_search\n  method: post\n  operationId: etsy_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/etsy_shop\n  method: get\n  operationId: etsy_shop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/etsy_shop\n  method: post\n  operationId: etsy_shop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/games_prices\n  method: get\n  operationId: games_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/games_prices\n  method: post\n  operationId: games_prices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/games_search\n  method: get\n  operationId: games_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/games_search\n\
  \  method: post\n  operationId: games_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gumtree_categories\n  method: get\n  operationId: gumtree_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gumtree_categories\n  method: post\n  operationId: gumtree_categories_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gumtree_product\n  method: get\n  operationId: gumtree_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/gumtree_product\n  method: post\n  operationId: gumtree_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gumtree_trending\n  method: get\n  operationId: gumtree_trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gumtree_trending\n  method: post\n  operationId: gumtree_trending_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hm_product\n  method: get\n\
  \  operationId: hm_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hm_product\n  method: post\n  operationId: hm_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hm_search\n  method: get\n  operationId: hm_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hm_search\n  method: post\n  operationId: hm_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/klarna_categories\n  method: get\n  operationId: klarna_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_categories\n  method: post\n  operationId: klarna_categories_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/klarna_offers\n  method: get\n  operationId: klarna_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_offers\n  method: post\n  operationId: klarna_offers_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/klarna_price_history\n  method: get\n  operationId: klarna_price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_price_history\n  method: post\n  operationId: klarna_price_history_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/klarna_product\n  method: get\n  operationId: klarna_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_product\n  method: post\n  operationId: klarna_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/klarna_products\n  method: get\n  operationId: klarna_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_products\n  method: post\n  operationId: klarna_products_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/klarna_reviews\n  method: get\n  operationId: klarna_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/klarna_reviews\n  method: post\n  operationId: klarna_reviews_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products_item\n  method: get\n  operationId: products_item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products_item\n  method: post\n  operationId: products_item_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products_prices\n  method: get\n  operationId: products_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products_prices\n  method: post\n  operationId: products_prices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products_search\n  method: get\n  operationId: products_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products_search\n  method: post\n\
  \  operationId: products_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recalls_recall\n  method: get\n  operationId: recalls_recall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recalls_recall\n  method: post\n  operationId: recalls_recall_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recalls_search\n  method: get\n  operationId: recalls_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recalls_search\n\
  \  method: post\n  operationId: recalls_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sephora_brands\n  method: get\n  operationId: sephora_brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sephora_brands\n  method: post\n  operationId: sephora_brands_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sephora_product\n  method: get\n  operationId: sephora_product\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sephora_product\n  method: post\n  operationId: sephora_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sephora_search\n  method: get\n  operationId: sephora_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sephora_search\n  method: post\n  operationId: sephora_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/target_product\n  method: get\n  operationId: target_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/target_product\n  method: post\n  operationId: target_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/walmart_offers\n  method: get\n  operationId: walmart_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/walmart_offers\n  method: post\n  operationId: walmart_offers_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/walmart_product\n  method: get\n  operationId: walmart_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/walmart_product\n  method: post\n  operationId: walmart_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/walmart_products\n  method: get\n  operationId: walmart_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/walmart_products\n  method: post\n  operationId: walmart_products_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/walmart_reviews\n  method: get\n  operationId: walmart_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/walmart_reviews\n  method: post\n  operationId: walmart_reviews_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/walmart_search\n\
  \  method: get\n  operationId: walmart_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/walmart_search\n  method: post\n  operationId: walmart_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback_send\n  method: get\n  operationId: feedback_send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feedback_send\n  method: post\n  operationId: feedback_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n \
  \     exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/productdatamcp-com/agentic-access/productdatamcp-com-agentic-access.yml
summary_line: 72 operations · 34 acting
tags:
- Product Data
- AI Agents
- Price Comparison
- Reviews
---
