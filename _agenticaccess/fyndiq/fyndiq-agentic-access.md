---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 22
api_specs:
- filename: fyndiq-articles-api-openapi.yml
  format: yaml
  label: Fyndiq Articles API
  slug: fyndiq-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-articles-api-openapi.yml
- filename: fyndiq-orders-api-openapi.yml
  format: yaml
  label: Fyndiq Orders API
  slug: fyndiq-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-orders-api-openapi.yml
- filename: fyndiq-carrier-codes-api-openapi.yml
  format: yaml
  label: Fyndiq Carrier Codes API
  slug: fyndiq-carrier-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-carrier-codes-api-openapi.yml
- filename: fyndiq-categories-api-openapi.yml
  format: yaml
  label: Fyndiq Categories API
  slug: fyndiq-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-categories-api-openapi.yml
- filename: fyndiq-financial-reports-api-openapi.yml
  format: yaml
  label: Fyndiq Financial Reports API
  slug: fyndiq-financial-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-financial-reports-api-openapi.yml
- filename: fyndiq-health-api-openapi.yml
  format: yaml
  label: Fyndiq Health API
  slug: fyndiq-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-health-api-openapi.yml
- filename: fyndiq-jobs-api-openapi.yml
  format: yaml
  label: Fyndiq Jobs API
  slug: fyndiq-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-jobs-api-openapi.yml
- filename: fyndiq-merchant-api-openapi.yml
  format: yaml
  label: Fyndiq Merchant API
  slug: fyndiq-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-merchant-api-openapi.yml
- filename: fyndiq-sales-funnels-api-openapi.yml
  format: yaml
  label: Fyndiq Sales Funnels API
  slug: fyndiq-sales-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-sales-funnels-api-openapi.yml
- filename: fyndiq-shipping-configurations-api-openapi.yml
  format: yaml
  label: Fyndiq Shipping Configurations API
  slug: fyndiq-shipping-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-shipping-configurations-api-openapi.yml
- filename: fyndiq-statuses-api-openapi.yml
  format: yaml
  label: Fyndiq Statuses API
  slug: fyndiq-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fyndiq/openapi/fyndiq-statuses-api-openapi.yml
consequence_counts:
  physical: 7
  read: 22
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fyndiq Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/orders/{article_row_id}/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/orders/{article_row_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/orders/{article_row_id}/fulfill
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/shipping-configurations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/shipping-configurations/{config_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/shipping-configurations/{config_id}
operation_count: 46
overview: 'Fyndiq exposes 46 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 17 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fyndiq
provider_slug: fyndiq
slug: fyndiq-agentic-access
source_filename: fyndiq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fyndiq-articles-api-openapi.yml, openapi/fyndiq-carrier-codes-api-openapi.yml,\n  openapi/fyndiq-categories-api-openapi.yml, openapi/fyndiq-financial-reports-api-openapi.yml,\n  openapi/fyndiq-health-api-openapi.yml, openapi/fyndiq-jobs-api-openapi.yml, openapi/fyndiq-merchant-api-openapi.yml,\n  openapi/fyndiq-orders-api-openapi.yml, openapi/fyndiq-sales-funnels-api-openapi.yml, openapi/fyndiq-shipping-configurations-api-openapi.yml,\n  openapi/fyndiq-statuses-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 22\n    acting: 24\n  by_consequence:\n    read: 22\n    write: 17\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /api/v1/articles\n  method: get\n  operationId: get_all_articles_api_v1_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n  method: post\n  operationId: create_article_api_v1_articles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/list\n  method: get\n  operationId: list_articles_api_v1_articles_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/bulk\n  method: put\n  operationId: article_bulk_action_put_api_v1_articles_bulk_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/bulk\n  method: post\n  operationId: article_bulk_action_post_api_v1_articles_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/csv\n  method: post\n  operationId: csv_import_articles_api_v1_articles_csv_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/articles/csv-imports\n  method: post\n  operationId: csv_import_list_post_api_v1_articles_csv_imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/csv-imports\n  method: get\n  operationId: csv_import_list_get_api_v1_articles_csv_imports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/csv-imports/{csv_import_id}\n  method: get\n  operationId: get_csv_import_api_v1_articles_csv_imports__csv_import_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/sku/{sku}\n\
  \  method: get\n  operationId: get_article_by_sku_api_v1_articles_sku__sku__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/sku/exists\n  method: post\n  operationId: batch_sku_exists_api_v1_articles_sku_exists_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{article_id}\n  method: get\n  operationId: get_article_api_v1_articles__article_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles/{article_id}\n  method: put\n  operationId: update_article_api_v1_articles__article_id__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{article_id}\n  method: delete\n  operationId: delete_article_api_v1_articles__article_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{article_id}/quantity\n  method: put\n  operationId: update_article_quantity_api_v1_articles__article_id__quantity_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles/{article_id}/price\n  method: put\n  operationId: update_article_price_api_v1_articles__article_id__price_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/articles/bulk\n  method: post\n  operationId: create_articles_api_v2_articles_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/articles/bulk\n  method: put\n  operationId: update_articles_api_v2_articles_bulk_put\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/carrier-codes\n  method: get\n  operationId: list_carrier_codes_api_v1_carrier_codes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories/{market}/{language}\n  method: get\n  operationId: get_all_categories_api_v1_categories__market___language__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/financial-reports/{report_id}\n  method: get\n  operationId: get_financial_report_api_v1_financial_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/merchants\n  method: get\n  operationId: list_jobs_for_merchant_api_v1_jobs_merchants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: create_moderation_job_api_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/merchant\n  method: patch\n  operationId: update_merchant_contact_api_v1_merchant_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/merchant\n  method: get\n  operationId: get_merchant_contact_api_v1_merchant_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/merchant/bank-data\n  method: get\n  operationId: get_merchant_bank_data_api_v1_merchant_bank_data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/merchant/pending-bank-data\n  method: get\n  operationId: get_merchant_pending_bank_data_api_v1_merchant_pending_bank_data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/merchant/pending-bank-data\n  method: post\n  operationId: submit_merchant_bank_data_for_approval_api_v1_merchant_pending_bank_data_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/merchant/dac7\n  method: get\n  operationId: get_merchant_dac7_api_v1_merchant_dac7_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/merchant/dac7\n  method: post\n  operationId: create_merchant_dac7_api_v1_merchant_dac7_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/merchant/dac7\n  method: put\n  operationId: update_merchant_dac7_api_v1_merchant_dac7_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: post\n  operationId: create_order_api_v1_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: get\n  operationId: get_all_orders_api_v1_orders_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{order_id}\n  method: get\n  operationId: get_order_api_v1_orders__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{article_row_id}/fulfill\n  method: put\n  operationId: fulfill_order_api_v1_orders__article_row_id__fulfill_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{article_row_id}/cancel\n  method: put\n  operationId: cancel_order_api_v1_orders__article_row_id__cancel_put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{article_row_id}/accept\n  method: put\n  operationId: accept_order_api_v1_orders__article_row_id__accept_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sales-funnels/products/{product_id}\n  method: get\n  operationId: get_product_sales_funnel_api_v1_sales_funnels_products__product_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shipping-configurations\n  method: post\n  operationId: create_shipping_configuration_api_v1_shipping_configurations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shipping-configurations\n  method: get\n  operationId: list_shipping_configurations_api_v1_shipping_configurations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shipping-configurations/{config_id}\n  method: get\n  operationId: get_shipping_configuration_api_v1_shipping_configurations__config_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shipping-configurations/{config_id}\n  method: patch\n  operationId: update_shipping_configuration_api_v1_shipping_configurations__config_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shipping-configurations/{config_id}\n  method: delete\n  operationId: delete_shipping_configuration_api_v1_shipping_configurations__config_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/statuses/batch\n  method: post\n  operationId: get_statuses_by_batch_id_api_v1_statuses_batch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statuses/sku\n  method: post\n  operationId: get_statuses_by_sku_api_v1_statuses_sku_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fyndiq/agentic-access/fyndiq-agentic-access.yml
summary_line: 46 operations · 24 acting
tags:
- Company
- Consumer
- Marketplace
- E-Commerce
- Retail
- Product
- Order
- Sweden
---
