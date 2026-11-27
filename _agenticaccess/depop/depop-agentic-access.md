---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 18
api_specs:
- filename: depop-api-status-api-openapi.yml
  format: yaml
  label: depop API status API
  slug: depop-api-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-api-status-api-openapi.yml
- filename: depop-authentication-api-openapi.yml
  format: yaml
  label: depop Authentication API
  slug: depop-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-authentication-api-openapi.yml
- filename: depop-docs-api-openapi.yml
  format: yaml
  label: depop Docs API
  slug: depop-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-docs-api-openapi.yml
- filename: depop-insights-api-openapi.yml
  format: yaml
  label: depop Insights API
  slug: depop-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-insights-api-openapi.yml
- filename: depop-orders-api-openapi.yml
  format: yaml
  label: depop Orders API
  slug: depop-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-orders-api-openapi.yml
- filename: depop-pricing-inspiration-api-openapi.yml
  format: yaml
  label: depop Pricing Inspiration API
  slug: depop-pricing-inspiration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-pricing-inspiration-api-openapi.yml
- filename: depop-products-api-openapi.yml
  format: yaml
  label: depop Products API
  slug: depop-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-api-openapi.yml
- filename: depop-products-by-product-id-api-openapi.yml
  format: yaml
  label: depop Products - By Product ID API
  slug: depop-products-by-product-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-product-id-api-openapi.yml
- filename: depop-products-by-sku-api-openapi.yml
  format: yaml
  label: depop Products - By SKU API
  slug: depop-products-by-sku-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-sku-api-openapi.yml
- filename: depop-products-by-slug-api-openapi.yml
  format: yaml
  label: depop Products - By Slug API
  slug: depop-products-by-slug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-by-slug-api-openapi.yml
- filename: depop-products-legacy-deprecated-api-openapi.yml
  format: yaml
  label: depop Products - Legacy (Deprecated) API
  slug: depop-products-legacy-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-products-legacy-deprecated-api-openapi.yml
- filename: depop-shop-management-api-openapi.yml
  format: yaml
  label: depop Shop Management API
  slug: depop-shop-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-shop-management-api-openapi.yml
- filename: depop-seller-api-api-openapi.yml
  format: yaml
  label: depop Seller API
  slug: depop-seller-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-seller-api-api-openapi.yml
- filename: depop-webhook-configuration-api-openapi.yml
  format: yaml
  label: depop Webhook Configuration API
  slug: depop-webhook-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depop/openapi/depop-webhook-configuration-api-openapi.yml
consequence_counts:
  physical: 5
  read: 18
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: depop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{purchase_id}/parcels/{parcel_id}/mark-as-shipped/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{purchase_id}/refund/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/products/by-product-id/{productId}/purchase/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/products/by-sku/{sku}/purchase/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/products/{sku}/purchase/
operation_count: 49
overview: 'depop exposes 49 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 26 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: depop
provider_slug: depop
slug: depop-agentic-access
source_filename: depop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/depop-api-status-api-openapi.yml, openapi/depop-authentication-api-openapi.yml,\n  openapi/depop-docs-api-openapi.yml, openapi/depop-insights-api-openapi.yml, openapi/depop-orders-api-openapi.yml,\n  openapi/depop-pricing-inspiration-api-openapi.yml, openapi/depop-products-api-openapi.yml,\n  openapi/depop-products-by-product-id-api-openapi.yml, openapi/depop-products-by-sku-api-openapi.yml,\n  openapi/depop-products-by-slug-api-openapi.yml, openapi/depop-products-legacy-deprecated-api-openapi.yml,\n  openapi/depop-shop-management-api-openapi.yml, openapi/depop-webhook-configuration-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected:\
  \ 18\n    acting: 31\n  by_consequence:\n    read: 18\n    write: 26\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth2/access-token/\n  method: post\n  operationId: exchangeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-docs/openapi.yaml\n  method: get\n  operationId: getOpenAPISpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/shop/live/\n  method: get\n  operationId: getShopInsightsLive\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/products/by-sku/{sku}/live/\n  method: get\n  operationId: getProductInsightsLiveBySku\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/products/by-slug/{slug}/live/\n  method: get\n  operationId: getProductInsightsLiveBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights/products/by-product-id/{productId}/live/\n  method: get\n  operationId: getProductInsightsLiveByProductId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/\n  method: get\n  operationId:\
  \ getAllOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{purchase_id}/\n  method: get\n  operationId: getOrderByPurchaseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{purchase_id}/parcels/{parcel_id}/mark-as-shipped/\n  method: post\n  operationId: markOrderAsShipped\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{purchase_id}/refund/\n  method: post\n  operationId: refundOrder\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pricing/inspiration/\n  method: post\n  operationId: getPricingInspiration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/\n  method: get\n  operationId: getAllProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/by-product-id/{productId}/\n  method: get\n  operationId: getProductById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/by-product-id/{productId}/\n  method: put\n  operationId: updateProductById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/\n  method: patch\n  operationId: patchProductById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/\n  method: delete\n  operationId: deleteProductById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/mark-as-sold/\n  method: post\n  operationId: markProductAsSoldById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/purchase/\n  method: post\n  operationId: triggerPurchaseById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/like/\n  method: post\n  operationId: triggerLikeById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-product-id/{productId}/offer/\n  method: post\n  operationId: submitOfferByProductId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/\n  method: put\n  operationId: createOrUpdateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/\n  method: patch\n  operationId: patchProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/\n  method: get\n  operationId: getProductBySku\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/products/by-sku/{sku}/\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/mark-as-sold/\n  method: post\n  operationId: markProductAsSold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/purchase/\n  method: post\n  operationId: triggerPurchaseBySku\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/like/\n  method: post\n  operationId: triggerLikeBySku\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-sku/{sku}/offer/\n  method: post\n  operationId: submitOfferBySku\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-slug/{slug}/\n  method: get\n\
  \  operationId: getProductBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/by-slug/{slug}/\n  method: put\n  operationId: updateProductBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-slug/{slug}/\n  method: patch\n  operationId: patchProductBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-slug/{slug}/\n  method: delete\n  operationId: deleteProductBySlug\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-slug/{slug}/mark-as-sold/\n  method: post\n  operationId: markProductAsSoldBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/by-slug/{slug}/offer/\n  method: post\n  operationId: submitOfferBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/products/{sku}/\n  method: put\n  operationId: createProductLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{sku}/\n  method: patch\n  operationId: patchProductLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{sku}/\n  method: get\n  operationId: getProductBySkuLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/products/{sku}/\n  method: delete\n  operationId: deleteProductLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{sku}/mark-as-sold/\n  method: post\n  operationId: markProductAsSoldLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{sku}/purchase/\n  method: post\n  operationId: triggerPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n \
  \     purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shop/\n  method: get\n  operationId: getSellerDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shop/seller-addresses/\n  method: get\n  operationId: getSellerAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shop/seller-addresses/{address_id}/shipping-providers/\n  method: get\n  operationId: getShippingProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/\n  method: post\n  operationId: createNewWebhookConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookConfigId}/\n  method: patch\n  operationId: updateWebhookConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookConfigId}/\n  method: delete\n  operationId: deleteWebhookConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/depop/agentic-access/depop-agentic-access.yml
summary_line: 49 operations · 31 acting
tags:
- Company
- Fashion
- Marketplace
- E-Commerce
- Resale
- Retail
- Inventory
- Order
- Sustainability
---
