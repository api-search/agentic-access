---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 53
api_specs:
- filename: pure-execution-api-openapi.yml
  format: yaml
  label: Pure Execution API
  slug: pure-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-execution-api-openapi.yml
- filename: pure-inventory-api-openapi.yml
  format: yaml
  label: Pure Inventory API
  slug: pure-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-inventory-api-openapi.yml
- filename: pure-listings-api-openapi.yml
  format: yaml
  label: Pure Listings API
  slug: pure-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-api-openapi.yml
- filename: pure-listings-legacy-api-openapi.yml
  format: yaml
  label: Pure Listings (Legacy) API
  slug: pure-listings-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-listings-legacy-api-openapi.yml
- filename: pure-marketplace-api-openapi.yml
  format: yaml
  label: Pure Marketplace API
  slug: pure-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-marketplace-api-openapi.yml
- filename: pure-offers-api-openapi.yml
  format: yaml
  label: Pure Offers API
  slug: pure-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-api-openapi.yml
- filename: pure-offers-legacy-api-openapi.yml
  format: yaml
  label: Pure Offers (Legacy) API
  slug: pure-offers-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-offers-legacy-api-openapi.yml
- filename: pure-orders-api-openapi.yml
  format: yaml
  label: Pure Orders API
  slug: pure-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-orders-api-openapi.yml
- filename: pure-organization-api-openapi.yml
  format: yaml
  label: Pure Organization API
  slug: pure-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-organization-api-openapi.yml
- filename: pure-products-api-openapi.yml
  format: yaml
  label: Pure Products API
  slug: pure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-api-openapi.yml
- filename: pure-products-legacy-api-openapi.yml
  format: yaml
  label: Pure Products (Legacy) API
  slug: pure-products-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-products-legacy-api-openapi.yml
- filename: pure-root-api-openapi.yml
  format: yaml
  label: Pure Root API
  slug: pure-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-root-api-openapi.yml
- filename: pure-vault-api-openapi.yml
  format: yaml
  label: Pure Vault API
  slug: pure-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pure/openapi/pure-vault-api-openapi.yml
consequence_counts:
  physical: 3
  read: 53
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pure Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/combine-shipments/v1
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /vault/apply-to-purchase-order/v1
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /vault/create-inbound-shipment/v1
operation_count: 69
overview: 'Pure exposes 69 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read, 13 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pure
provider_slug: pure
slug: pure-agentic-access
source_filename: pure-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pure-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    connected: 53\n    acting: 16\n  by_consequence:\n    read: 53\n    write: 13\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /healthcheck/v1\n  method: get\n  operationId: getHealthcheckV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-analytics/v1\n  method: get\n  operationId: getProductsGetProductAnalyticsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /products/get-product-analytics/v2\n  method: post\n  operationId: postProductsGetProductAnalyticsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-activity/v1\n  method: get\n  operationId: getProductsGetProductActivityV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-order-book/v1\n  method: get\n  operationId: getProductsGetProductOrderBookV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/orderbook/v2\n  method: get\n  operationId: getProductsOrderbookV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /products/v3\n  method: get\n  operationId: getProductsV3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/catalog/v1\n  method: get\n  operationId: getProductsCatalogV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search/v1\n  method: get\n  operationId: getProductsSearchV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search-products/v2\n  method: get\n  operationId: getProductsSearchProductsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/search-products/v3\n  method: get\n  operationId: getProductsSearchProductsV3\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-options/v1\n  method: get\n  operationId: getProductsGetProductOptionsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-certificate-providers/v1\n  method: get\n  operationId: getProductsGetCertificateProvidersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-attributes/v1\n  method: get\n  operationId: getProductsGetProductAttributesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-materials/v1\n  method: get\n  operationId: getProductsGetProductMaterialsV1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-products/v1\n  method: get\n  operationId: getProductsGetProductsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-products/v2\n  method: get\n  operationId: getProductsGetProductsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-categories/v1\n  method: get\n  operationId: getProductsGetProductCategoriesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-subcategories/v1\n  method: get\n  operationId: getProductsGetProductSubcategoriesV1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/get-product-manufacturers/v1\n  method: get\n  operationId: getProductsGetProductManufacturersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/get-spot-price/v1\n  method: get\n  operationId: getMarketplaceGetSpotPriceV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/get-recommended-shipping-date/v1\n  method: get\n  operationId: getMarketplaceGetRecommendedShippingDateV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/get-sitemap-products/v1\n  method: get\n  operationId: getMarketplaceGetSitemapProductsV1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/get-marketplace-stats/v1\n  method: get\n  operationId: getMarketplaceGetMarketplaceStatsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/get-organization/v1\n  method: get\n  operationId: getOrganizationGetOrganizationV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/update-organization/v1\n  method: patch\n  operationId: patchOrganizationUpdateOrganizationV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /organization/get-payout-methods/v1\n  method: get\n  operationId: getOrganizationGetPayoutMethodsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/get-watchlist/v1\n  method: get\n  operationId: getOrganizationGetWatchlistV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/create-watchlist/v1\n  method: post\n  operationId: postOrganizationCreateWatchlistV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organization/update-watchlist/v1\n  method: patch\n\
  \  operationId: patchOrganizationUpdateWatchlistV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organization/delete-watchlist/v1\n  method: delete\n  operationId: deleteOrganizationDeleteWatchlistV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/get-purchase-orders/v1\n  method: get\n  operationId: getOrdersGetPurchaseOrdersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/get-sale-orders/v1\n\
  \  method: get\n  operationId: getOrdersGetSaleOrdersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/get-purchase-order/v1\n  method: get\n  operationId: getOrdersGetPurchaseOrderV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/get-payouts/v1\n  method: get\n  operationId: getOrdersGetPayoutsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/combine-shipments/v1\n  method: post\n  operationId: postOrdersCombineShipmentsV1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/get-combine-shipments-job/v1\n  method: get\n  operationId: getOrdersGetCombineShipmentsJobV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/get-active-combine-shipments-job/v1\n  method: get\n  operationId: getOrdersGetActiveCombineShipmentsJobV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/create-listing/v1\n  method: post\n  operationId: postListingsCreateListingV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /listings/get-listings/v1\n  method: get\n  operationId: getListingsGetListingsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/get-listings/v2\n  method: get\n  operationId: getListingsGetListingsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/get-listing-stats/v1\n  method: get\n  operationId: getListingsGetListingStatsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/delete-listing/v1\n  method: delete\n  operationId: deleteListingsDeleteListingV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/update-listing/v1\n  method: patch\n  operationId: patchListingsUpdateListingV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offers/create-offer/v1\n  method: post\n  operationId: postOffersCreateOfferV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offers/get-offers/v1\n  method: get\n  operationId: getOffersGetOffersV1\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers/get-offers/v2\n  method: get\n  operationId: getOffersGetOffersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers/get-offer-stats/v1\n  method: get\n  operationId: getOffersGetOfferStatsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers/delete-offer/v1\n  method: delete\n  operationId: deleteOffersDeleteOfferV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offers/update-offer/v1\n  method: patch\n  operationId: patchOffersUpdateOfferV1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inventory/get-inventory/v1\n  method: get\n  operationId: getInventoryGetInventoryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/get-inventory-stats/v1\n  method: get\n  operationId: getInventoryGetInventoryStatsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-outbound-requests/v2\n  method: get\n  operationId: getVaultGetOutboundRequestsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /vault/get-outbound-request/v2\n  method: get\n  operationId: getVaultGetOutboundRequestV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-intake-address/v1\n  method: get\n  operationId: getVaultGetIntakeAddressV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-inventory/v1\n  method: get\n  operationId: getVaultGetInventoryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-inventory-item/v1\n  method: get\n  operationId: getVaultGetInventoryItemV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-inbound-shipments/v1\n\
  \  method: get\n  operationId: getVaultGetInboundShipmentsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-inbound-shipment/v1\n  method: get\n  operationId: getVaultGetInboundShipmentV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/quote-inbound-label/v1\n  method: post\n  operationId: postVaultQuoteInboundLabelV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vault/create-inbound-shipment/v1\n  method: post\n  operationId: postVaultCreateInboundShipmentV1\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vault/get-outbound-shipments/v1\n  method: get\n  operationId: getVaultGetOutboundShipmentsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/get-outbound-shipment/v1\n  method: get\n  operationId: getVaultGetOutboundShipmentV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/apply-to-purchase-order/v1\n  method: post\n  operationId: postVaultApplyToPurchaseOrderV1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vault/get-purchase-order-apply/v1\n  method: get\n  operationId: getVaultGetPurchaseOrderApplyV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /execution/v3/sell/quotes\n  method: post\n  operationId: postExecutionV3SellQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /execution/v3/sell/quotes/{quoteId}/execute\n  method: post\n  operationId: postExecutionV3SellQuotesByQuoteIdExecute\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /execution/v2/trading-status\n  method: get\n  operationId: getExecutionV2TradingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /execution/payout-methods/v1\n  method: get\n  operationId: getExecutionPayoutMethodsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pure/agentic-access/pure-agentic-access.yml
summary_line: 69 operations · 16 acting
tags:
- Company
- Precious Metals
- Marketplace
- Bullion
- Coins
- Trading
- Commerce
- Vault
---
