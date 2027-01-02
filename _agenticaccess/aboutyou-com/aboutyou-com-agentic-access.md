---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 23
api_specs:
- filename: aboutyou-com-brands-api-openapi.yml
  format: yaml
  label: ABOUT YOU Brands API
  slug: aboutyou-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-brands-api-openapi.yml
- filename: aboutyou-com-categories-api-openapi.yml
  format: yaml
  label: ABOUT YOU Categories API
  slug: aboutyou-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-categories-api-openapi.yml
- filename: aboutyou-com-countries-api-openapi.yml
  format: yaml
  label: ABOUT YOU Countries API
  slug: aboutyou-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-countries-api-openapi.yml
- filename: aboutyou-com-orders-api-openapi.yml
  format: yaml
  label: ABOUT YOU Orders API
  slug: aboutyou-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-orders-api-openapi.yml
- filename: aboutyou-com-products-api-openapi.yml
  format: yaml
  label: ABOUT YOU Products API
  slug: aboutyou-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-products-api-openapi.yml
- filename: aboutyou-com-reports-api-openapi.yml
  format: yaml
  label: ABOUT YOU Reports API
  slug: aboutyou-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-reports-api-openapi.yml
- filename: aboutyou-com-results-api-openapi.yml
  format: yaml
  label: ABOUT YOU Results API
  slug: aboutyou-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-results-api-openapi.yml
- filename: aboutyou-com-webhooks-api-openapi.yml
  format: yaml
  label: ABOUT YOU Webhooks API
  slug: aboutyou-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aboutyou-com/openapi/aboutyou-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 23
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ABOUT YOU Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/ship
operation_count: 34
overview: 'ABOUT YOU exposes 34 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 8 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ABOUT YOU
provider_slug: aboutyou-com
slug: aboutyou-com-agentic-access
source_filename: aboutyou-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/aboutyou-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 23\n    acting: 11\n  by_consequence:\n    read: 23\n    write: 8\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/webhooks/types\n  method: get\n  operationId: scapi_app_endpoints_webhook_api_get_webhook_event_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: get\n  operationId: scapi_app_endpoints_webhook_api_get_webhook_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: post\n  operationId: scapi_app_endpoints_webhook_api_post_webhook_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{subscription_id}\n  method: get\n  operationId: scapi_app_endpoints_webhook_api_get_webhook_subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{subscription_id}\n  method: delete\n  operationId: scapi_app_endpoints_webhook_api_delete_webhook_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{subscription_id}\n  method: patch\n  operationId: scapi_app_endpoints_webhook_api_update_webhook_subscription_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/\n  method: get\n  operationId: scapi_app_endpoints_product_api_get_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/\n  method: post\n  operationId: scapi_app_endpoints_product_api_upsert_product\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/rejected\n  method: get\n  operationId: scapi_app_endpoints_product_api_get_rejected_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/status\n  method: put\n  operationId: scapi_app_endpoints_product_api_update_product_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/stocks\n  method: put\n  operationId: scapi_app_endpoints_product_api_update_stock\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/prices\n  method: put\n  operationId: scapi_app_endpoints_product_api_update_price\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{sku}\n  method: delete\n  operationId: scapi_app_endpoints_product_api_delete_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/categories/\n  method: get\n  operationId: scapi_app_endpoints_category_api_list_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories/{category_id}/attribute-groups\n  method: get\n  operationId: scapi_app_endpoints_category_api_list_attribute_groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries/\n  method: get\n  operationId: scapi_app_endpoints_country_api_get_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brands/\n  method: get\n  operationId: scapi_app_endpoints_brand_api_list_brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/products\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_product_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/status\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_product_status_update_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/stocks\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_stock_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/prices\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_price_batch_results\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/cancel-orders\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_cancel_order_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/return-orders\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_return_order_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/results/ship-orders\n  method: get\n  operationId: scapi_app_endpoints_result_api_get_ship_order_batch_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/carriers/\n\
  \  method: get\n  operationId: scapi_app_endpoints_order_api_get_carriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/\n  method: get\n  operationId: scapi_app_endpoints_order_api_get_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{order_number}/delivery_document\n  method: get\n  operationId: scapi_app_endpoints_order_api_get_delivery_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{order_number}/invoice\n  method: get\n  operationId: scapi_app_endpoints_order_api_get_order_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/orders/{order_number}/invoices\n  method: get\n  operationId: scapi_app_endpoints_order_api_get_order_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/cancel\n  method: post\n  operationId: scapi_app_endpoints_order_api_cancel_order_items\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/ship\n  method: post\n  operationId: scapi_app_endpoints_order_api_ship_order_items\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/return\n  method: post\n  operationId: scapi_app_endpoints_order_api_return_order_items\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/\n  method: get\n  operationId: scapi_app_endpoints_report_api_list_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{report_id}/download\n  method: get\n  operationId: scapi_app_endpoints_report_api_download_report\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aboutyou-com/agentic-access/aboutyou-com-agentic-access.yml
summary_line: 34 operations · 11 acting
tags:
- Fashion
- Accessories
- Kids Clothing
- Men's Clothing
- E-Commerce
- Marketplace
- Retail
- Sellers
- Orders
- Inventory
- Webhooks
---
