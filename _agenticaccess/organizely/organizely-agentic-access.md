---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 26
api_specs:
- filename: organizely-adjustment-reasons-api-openapi.yml
  format: yaml
  label: Organizely Adjustment Reasons API
  slug: organizely-adjustment-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-adjustment-reasons-api-openapi.yml
- filename: organizely-bills-of-materials-api-openapi.yml
  format: yaml
  label: Organizely Bills of Materials API
  slug: organizely-bills-of-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-bills-of-materials-api-openapi.yml
- filename: organizely-custom-field-definitions-api-openapi.yml
  format: yaml
  label: Organizely Custom Field Definitions API
  slug: organizely-custom-field-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-custom-field-definitions-api-openapi.yml
- filename: organizely-inventory-adjustments-api-openapi.yml
  format: yaml
  label: Organizely Inventory Adjustments API
  slug: organizely-inventory-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-adjustments-api-openapi.yml
- filename: organizely-inventory-bins-api-openapi.yml
  format: yaml
  label: Organizely Inventory Bins API
  slug: organizely-inventory-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-bins-api-openapi.yml
- filename: organizely-inventory-levels-api-openapi.yml
  format: yaml
  label: Organizely Inventory Levels API
  slug: organizely-inventory-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-levels-api-openapi.yml
- filename: organizely-inventory-lots-api-openapi.yml
  format: yaml
  label: Organizely Inventory Lots API
  slug: organizely-inventory-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-lots-api-openapi.yml
- filename: organizely-lots-api-openapi.yml
  format: yaml
  label: Organizely Lots API
  slug: organizely-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-lots-api-openapi.yml
- filename: organizely-production-batches-api-openapi.yml
  format: yaml
  label: Organizely Production Batches API
  slug: organizely-production-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-production-batches-api-openapi.yml
- filename: organizely-products-api-openapi.yml
  format: yaml
  label: Organizely Products API
  slug: organizely-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-products-api-openapi.yml
- filename: organizely-purchase-orders-api-openapi.yml
  format: yaml
  label: Organizely Purchase Orders API
  slug: organizely-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-purchase-orders-api-openapi.yml
- filename: organizely-sales-channels-api-openapi.yml
  format: yaml
  label: Organizely Sales Channels API
  slug: organizely-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-sales-channels-api-openapi.yml
- filename: organizely-store-locations-api-openapi.yml
  format: yaml
  label: Organizely Store Locations API
  slug: organizely-store-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-store-locations-api-openapi.yml
- filename: organizely-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Suppliers API
  slug: organizely-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-suppliers-api-openapi.yml
- filename: organizely-variant-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Variant Suppliers API
  slug: organizely-variant-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variant-suppliers-api-openapi.yml
- filename: organizely-variants-api-openapi.yml
  format: yaml
  label: Organizely Variants API
  slug: organizely-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variants-api-openapi.yml
- filename: organizely-work-orders-api-openapi.yml
  format: yaml
  label: Organizely Work Orders API
  slug: organizely-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-work-orders-api-openapi.yml
consequence_counts:
  physical: 1
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Organizely Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/variant-suppliers/bulk-update
operation_count: 27
overview: 'Organizely exposes 27 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Organizely
provider_slug: organizely
slug: organizely-agentic-access
source_filename: organizely-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/organizely-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 26\n    acting: 1\n  by_consequence:\n    read: 26\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/purchase-orders\n  method: get\n  operationId: listPurchaseOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/purchase-orders/{id}\n  method: get\n  operationId: getPurchaseOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/public/v1/custom-field-definitions\n  method: get\n  operationId: listCustomFieldDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/variants\n  method: get\n  operationId: listVariants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/variants/{id}\n  method: get\n  operationId:\
  \ getVariant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/inventory-levels\n  method: get\n  operationId: listInventoryLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/store-locations\n  method: get\n  operationId: listStoreLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sales-channels\n  method: get\n  operationId: listSalesChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/inventory-adjustments\n  method: get\n  operationId: listInventoryAdjustments\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/inventory-adjustments/{id}\n  method: get\n  operationId: getInventoryAdjustment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/adjustment-reasons\n  method: get\n  operationId: listAdjustmentReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/suppliers\n  method: get\n  operationId: listSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/suppliers/{id}\n  method: get\n  operationId: getSupplier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/variant-suppliers\n  method: get\n  operationId: listVariantSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/variant-suppliers/bulk-update\n  method: post\n  operationId: bulkUpdateVariantSupplierTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/lots\n  method: get\n  operationId: listLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/lots/{id}\n  method: get\n\
  \  operationId: getLot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/inventory-lots\n  method: get\n  operationId: listInventoryLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/inventory-bins\n  method: get\n  operationId: listInventoryBins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/work-orders\n  method: get\n  operationId: listWorkOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/work-orders/{id}\n  method: get\n  operationId: getWorkOrder\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/production-batches\n  method: get\n  operationId: listProductionBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/production-batches/{id}\n  method: get\n  operationId: getProductionBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/bom-lines\n  method: get\n  operationId: listBomLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/variants/{id}/bom\n  method: get\n  operationId: getVariantBom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/organizely/agentic-access/organizely-agentic-access.yml
summary_line: 27 operations · 1 acting
tags:
- Company
- Manufacturing
- Inventory
- Purchasing
- ERP
- Shopify
- MCP
- Business Intelligence
---
