---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 25
api_specs:
- filename: rever-catalog-api-openapi.yml
  format: yaml
  label: REVER Catalog API
  slug: rever-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-catalog-api-openapi.yml
- filename: rever-exchanges-api-openapi.yml
  format: yaml
  label: REVER Exchanges API
  slug: rever-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-exchanges-api-openapi.yml
- filename: rever-logistics-api-openapi.yml
  format: yaml
  label: REVER Logistics API
  slug: rever-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-logistics-api-openapi.yml
- filename: rever-orders-api-openapi.yml
  format: yaml
  label: REVER Orders API
  slug: rever-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-orders-api-openapi.yml
- filename: rever-processes-api-openapi.yml
  format: yaml
  label: REVER Processes API
  slug: rever-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-processes-api-openapi.yml
- filename: rever-return-reasons-api-openapi.yml
  format: yaml
  label: REVER Return Reasons API
  slug: rever-return-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-return-reasons-api-openapi.yml
- filename: rever-settings-api-openapi.yml
  format: yaml
  label: REVER Settings API
  slug: rever-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-settings-api-openapi.yml
- filename: rever-gift-cards-api-openapi.yml
  format: yaml
  label: REVER Gift Cards API
  slug: rever-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-gift-cards-api-openapi.yml
- filename: rever-promo-codes-api-openapi.yml
  format: yaml
  label: REVER Promo Codes API
  slug: rever-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-promo-codes-api-openapi.yml
consequence_counts:
  physical: 5
  read: 25
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: REVER Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/logistics/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/logistics/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/ops/mark_as_refunded_externally
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/ops/transition_lkss
operation_count: 41
overview: 'REVER exposes 41 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 11 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: REVER
provider_slug: rever
slug: rever-agentic-access
source_filename: rever-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/rever-admin-openapi.yml, openapi/rever-custom-integration-openapi.yml, openapi/rever-storefront-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 25\n    acting: 16\n  by_consequence:\n    read: 25\n    write: 11\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/configs/branding/{ecommerce_id}\n  method: get\n  operationId: FindBranding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/exchangeconditions/{ecommerce_id}\n  method: get\n  operationId: FindExchangeConditions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/exchangeorders/{ecommerce_id}\n  method: get\n  operationId: FindExchangeOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/logisticsetting/{ecommerce_id}\n  method: get\n  operationId: FindLogisticSetting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/refunds\n  method: get\n  operationId: FindRefundConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/returnconditions/{ecommerce_id}\n  method: get\n  operationId: FindReturnProcessConditions\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/ecommerces/{ecommerce_id}/warehouses\n  method: get\n  operationId: FindWarehousesByEcommerce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/returns/{ecommerce_id}/import_return\n  method: post\n  operationId: ImportReturn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ops/ecommerce/review\n  method: post\n  operationId: ReviewItemsGeneric\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/processes/summaries\n  method: get\n  operationId: GetReturnSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/processes/ecommerce/{platform_process_id}\n  method: get\n  operationId: GetReturnSummaryByPlatform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/processes/{process_id}\n  method: get\n  operationId: GetReturnSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/processes/{process_id}/patch\n  method: patch\n  operationId: PatchReturnProcess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ops/mark_as_refunded_externally\n  method: post\n  operationId: MarkAsRefundedExternally\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ops/update_lkss\n  method: post\n  operationId: UpdateLKSS\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ops/transition_lkss\n\
  \  method: post\n  operationId: TransitionLKSS\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logistics/{process_id}/presigned_url_label\n  method: get\n  operationId: GetPresignedURLLabel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/processes/{process_id}/logistics\n  method: get\n  operationId: GetReverseDeliveryInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/processes/{process_id}/logistics\n  method: post\n  operationId: UpdateLogistics\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logistics/pickup\n  method: post\n  operationId: CreatePickup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/processes/{process_id}/documents\n  method: get\n  operationId: GetReturnDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ops/submit_authorization\n  method: post\n  operationId: SubmitAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/processes/{process_id}/authorization_status\n  method: get\n  operationId: GetAuthorizationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logistics/orders\n  method: post\n  operationId: SaveManuallyCreatedLogisticOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logistics/orders\n  method: put\n  operationId: CreateOrderV2\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/configs/ecommerce/{ecommerce_id}\n  method: get\n  operationId: FindEcommerce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/configs/warehouses/{id}\n  method: get\n  operationId: FindWarehouse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}\n  method: get\n  operationId: getOrderById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n\
  \  operationId: getOrderByNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createExchangeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/transactions\n  method: get\n  operationId: getOrderTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /products/{product_id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /menu\n  method: get\n  operationId: getMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promocodes\n  method: post\n  operationId: createPromocode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promocodes/{code}\n  method: get\n  operationId: getPromocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /promocodes/{code}\n  method: delete\n  operationId: deletePromocode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /giftcards\n  method: post\n  operationId: createGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /giftcards/{platform_id}\n  method: get\n  operationId: getGiftCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /giftcards/{platform_id}\n  method: delete\n  operationId: deleteGiftCard\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/configs/return-reasons/find\n  method: get\n  operationId: GetReturnReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rever/agentic-access/rever-agentic-access.yml
summary_line: 41 operations · 16 acting
tags:
- Company
- Returns
- Exchange
- E-Commerce
- Reverse Logistics
- Refunds
- Webhook
- MCP
---
