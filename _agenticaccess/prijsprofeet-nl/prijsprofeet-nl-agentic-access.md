---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 30
api_specs:
- filename: prijsprofeet-nl-deals-api-openapi.yml
  format: yaml
  label: PrijsProfeet Deals API
  slug: prijsprofeet-nl-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-deals-api-openapi.yml
- filename: prijsprofeet-nl-health-api-openapi.yml
  format: yaml
  label: PrijsProfeet Health API
  slug: prijsprofeet-nl-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-health-api-openapi.yml
- filename: prijsprofeet-nl-matching-api-openapi.yml
  format: yaml
  label: PrijsProfeet Matching API
  slug: prijsprofeet-nl-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-matching-api-openapi.yml
- filename: prijsprofeet-nl-partners-api-openapi.yml
  format: yaml
  label: PrijsProfeet Partners API
  slug: prijsprofeet-nl-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-partners-api-openapi.yml
- filename: prijsprofeet-nl-private-label-api-openapi.yml
  format: yaml
  label: PrijsProfeet Private Label API
  slug: prijsprofeet-nl-private-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-private-label-api-openapi.yml
- filename: prijsprofeet-nl-products-api-openapi.yml
  format: yaml
  label: PrijsProfeet Products API
  slug: prijsprofeet-nl-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-products-api-openapi.yml
- filename: prijsprofeet-nl-reports-api-openapi.yml
  format: yaml
  label: PrijsProfeet Reports API
  slug: prijsprofeet-nl-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-reports-api-openapi.yml
- filename: prijsprofeet-nl-search-api-openapi.yml
  format: yaml
  label: PrijsProfeet Search API
  slug: prijsprofeet-nl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-search-api-openapi.yml
- filename: prijsprofeet-nl-shelf-prices-api-openapi.yml
  format: yaml
  label: PrijsProfeet Shelf Prices API
  slug: prijsprofeet-nl-shelf-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-shelf-prices-api-openapi.yml
- filename: prijsprofeet-nl-sla-api-openapi.yml
  format: yaml
  label: PrijsProfeet Sla API
  slug: prijsprofeet-nl-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prijsprofeet-nl/openapi/prijsprofeet-nl-sla-api-openapi.yml
consequence_counts:
  read: 30
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PrijsProfeet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'PrijsProfeet exposes 33 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PrijsProfeet
provider_slug: prijsprofeet-nl
slug: prijsprofeet-nl-agentic-access
source_filename: prijsprofeet-nl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/prijsprofeet-nl-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 30\n    acting: 3\n  by_consequence:\n    read: 30\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/changes\n\
  \  method: get\n  operationId: list_product_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{product_id}\n  method: get\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{product_id}/price-history\n  method: get\n  operationId: get_price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{product_id}/forecast\n  method: get\n  operationId: get_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/search/{query}\n  method: get\n  operationId: search_products_by_path\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/folder/{folder_id}\n  method: get\n  operationId: list_products_by_folder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/retailer/{retailer}\n  method: get\n  operationId: list_products_by_retailer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/promotional/all\n  method: get\n  operationId: list_promotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search_products\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: list_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filter-stats\n  method: get\n  operationId: get_filter_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/match/ean/{ean}\n  method: get\n  operationId: match_by_ean\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/match/product/{product_id}\n  method: get\n  operationId: match_by_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/match/compare/{ean}\n  method: get\n  operationId: compare_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/match/stats\n  method: get\n  operationId: get_ean_coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/match/ingredients\n  method: post\n  operationId: match_ingredients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shelf-prices\n  method: get\n  operationId: search_shelf_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/shelf-prices/history\n  method: get\n  operationId: list_shelf_price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/private-label-equivalents\n  method: get\n  operationId: list_private_label_equivalents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/top\n  method: get\n  operationId: list_top_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/brand/{brand}\n  method: get\n  operationId: list_brand_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/summary\n\
  \  method: get\n  operationId: get_deals_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/popular\n  method: get\n  operationId: list_popular_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/by-type\n  method: get\n  operationId: list_deals_by_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/new\n  method: get\n  operationId: list_new_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partner/signup\n  method: post\n  operationId: request_free_key\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/usage\n  method: get\n  operationId: get_partner_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sla/summary\n  method: get\n  operationId: get_sla_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: post\n  operationId: create_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/reports\n  method: get\n  operationId: list_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{report_id}\n  method: get\n  operationId: get_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prijsprofeet-nl/agentic-access/prijsprofeet-nl-agentic-access.yml
summary_line: 33 operations · 3 acting
tags:
- Price Comparison
- Supermarket Deals
- Dutch
- E-Commerce
- Retail
---
