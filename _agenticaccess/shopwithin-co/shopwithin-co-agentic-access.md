---
acting_count: 0
action_class_counts:
  connected: 44
api_specs:
- filename: shopwithin-co-boutiques-api-openapi.yml
  format: yaml
  label: Within Boutiques API
  slug: shopwithin-co-boutiques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-boutiques-api-openapi.yml
- filename: shopwithin-co-designers-api-openapi.yml
  format: yaml
  label: Within Designers API
  slug: shopwithin-co-designers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-designers-api-openapi.yml
- filename: shopwithin-co-duty-api-openapi.yml
  format: yaml
  label: Within Duty API
  slug: shopwithin-co-duty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-duty-api-openapi.yml
- filename: shopwithin-co-ideas-api-openapi.yml
  format: yaml
  label: Within Ideas API
  slug: shopwithin-co-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-ideas-api-openapi.yml
- filename: shopwithin-co-notes-api-openapi.yml
  format: yaml
  label: Within Notes API
  slug: shopwithin-co-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-notes-api-openapi.yml
- filename: shopwithin-co-pieces-api-openapi.yml
  format: yaml
  label: Within Pieces API
  slug: shopwithin-co-pieces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-pieces-api-openapi.yml
- filename: shopwithin-co-sizes-api-openapi.yml
  format: yaml
  label: Within Sizes API
  slug: shopwithin-co-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-sizes-api-openapi.yml
- filename: shopwithin-co-tools-api-openapi.yml
  format: yaml
  label: Within Tools API
  slug: shopwithin-co-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-tools-api-openapi.yml
- filename: shopwithin-co-trending-api-openapi.yml
  format: yaml
  label: Within Trending API
  slug: shopwithin-co-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-trending-api-openapi.yml
- filename: shopwithin-co-prices-api-openapi.yml
  format: yaml
  label: Within Prices API
  slug: shopwithin-co-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-prices-api-openapi.yml
- filename: shopwithin-co-catalog-api-openapi.yml
  format: yaml
  label: Within Catalog API
  slug: shopwithin-co-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopwithin-co/openapi/shopwithin-co-catalog-api-openapi.yml
consequence_counts:
  read: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Within Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 44
overview: 'Within exposes 44 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Within
provider_slug: shopwithin-co
slug: shopwithin-co-agentic-access
source_filename: shopwithin-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/shopwithin-co-boutiques-api-openapi.yml, openapi/shopwithin-co-catalog-api-openapi.yml, openapi/shopwithin-co-designers-api-openapi.yml,\n  openapi/shopwithin-co-duty-api-openapi.yml, openapi/shopwithin-co-ideas-api-openapi.yml, openapi/shopwithin-co-notes-api-openapi.yml, openapi/shopwithin-co-pieces-api-openapi.yml,\n  openapi/shopwithin-co-prices-api-openapi.yml, openapi/shopwithin-co-sizes-api-openapi.yml, openapi/shopwithin-co-tools-api-openapi.yml, openapi/shopwithin-co-trending-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing\n  this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 44\n  by_consequence:\n    read: 44\n  human_in_the_loop_required: 0\noperations:\n- path: /boutiques\n\
  \  method: get\n  operationId: list_boutiques\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boutiques/{boutique}/shelf\n  method: get\n  operationId: boutique_shelf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory\n  method: get\n  operationId: boutique_directory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directory/boutique\n  method: get\n  operationId: boutique_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /delivery\n  method: get\n  operationId: delivery_and_returns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/search\n  method: post\n  operationId: search_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/lookup\n  method: post\n  operationId: lookup_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/product\n  method: post\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}/sales\n  method: get\n  operationId: designer_sales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}/wait-or-buy\n \
  \ method: get\n  operationId: wait_or_buy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}/preowned-vs-new\n  method: get\n  operationId: preowned_vs_new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}/sizes/{size}\n  method: get\n  operationId: designer_in_size\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /where-to-buy\n  method: get\n  operationId: where_to_buy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prices\n  method: get\n  operationId: price_check\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}\n  method: get\n  operationId: designer_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /designers/{designer}/similar\n  method: get\n  operationId: brands_like\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carry_home\n  method: get\n  operationId: carry_home\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /duty/estimate\n  method: get\n  operationId: estimate_duty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifts\n  method: get\n  operationId:\
  \ gift_ideas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outfits\n  method: get\n  operationId: outfit_ideas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notes\n  method: get\n  operationId: find_notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/answer\n  method: get\n  operationId: piece_answer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces\n  method: get\n  operationId: search_pieces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /pieces/{boutique}/{id}\n  method: get\n  operationId: get_piece\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/similar\n  method: get\n  operationId: similar_pieces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/fit\n  method: get\n  operationId: piece_fit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visual-search\n  method: post\n  operationId: visual_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /new-arrivals\n  method: get\n  operationId: new_arrivals\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sale\n  method: get\n  operationId: on_sale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pickup\n  method: get\n  operationId: pickup_today\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/wear-with\n  method: get\n  operationId: wear_with\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/delivered-price\n  method: get\n  operationId: delivered_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n\
  \  method: post\n  operationId: compare_pieces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/price-history\n  method: get\n  operationId: price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/discount\n  method: get\n  operationId: discount_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deals\n  method: get\n  operationId: deals_finder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /money-rate\n  method: get\n  operationId: money_rate\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sizes/compare\n  method: get\n  operationId: compare_brand_sizes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pieces/{boutique}/{id}/fits-like-mine\n  method: get\n  operationId: fits_like_mine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sizes/{size}/designers\n  method: get\n  operationId: designers_in_size\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sizes/convert\n  method: get\n  operationId: convert_size\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n\
  \  method: get\n  operationId: list_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{tool}\n  method: post\n  operationId: call_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending\n  method: get\n  operationId: trending_now\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\nnote: POST operations are classed as read. The provider documents that every tool only reads (https://shopwithin.co/agents), the live MCP server\n  annotates its tools readOnlyHint true, and the UCP contract describes itself as read only.\n"
source_yaml_url: https://artifacts.apis.io/shopwithin-co/agentic-access/shopwithin-co-agentic-access.yml
summary_line: 44 operations
tags:
- Fashion
- Marketplace
- Luxury
- Boutique
- E-Commerce
- Shopping
- MCP
---
