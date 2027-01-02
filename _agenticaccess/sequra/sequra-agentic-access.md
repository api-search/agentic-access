---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 24
api_specs:
- filename: sequra-api-accounts-api-openapi.yml
  format: yaml
  label: seQura API Accounts API
  slug: sequra-api-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-api-accounts-api-openapi.yml
- filename: sequra-colonies-api-openapi.yml
  format: yaml
  label: seQura Colonies API
  slug: sequra-colonies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-colonies-api-openapi.yml
- filename: sequra-deliveryreports-api-openapi.yml
  format: yaml
  label: seQura Delivery Reports API
  slug: sequra-deliveryreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-deliveryreports-api-openapi.yml
- filename: sequra-disbursement-api-openapi.yml
  format: yaml
  label: seQura Disbursement API
  slug: sequra-disbursement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-disbursement-api-openapi.yml
- filename: sequra-merchant-stores-api-openapi.yml
  format: yaml
  label: seQura Merchant Stores API
  slug: sequra-merchant-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-stores-api-openapi.yml
- filename: sequra-merchant-users-api-openapi.yml
  format: yaml
  label: seQura Merchant Users API
  slug: sequra-merchant-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-merchant-users-api-openapi.yml
- filename: sequra-order-update-api-openapi.yml
  format: yaml
  label: seQura Order Update API
  slug: sequra-order-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-order-update-api-openapi.yml
- filename: sequra-orders-api-openapi.yml
  format: yaml
  label: seQura Orders API
  slug: sequra-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-orders-api-openapi.yml
- filename: sequra-payment-methods-api-openapi.yml
  format: yaml
  label: seQura Payment Methods API
  slug: sequra-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-methods-api-openapi.yml
- filename: sequra-payment-receipts-api-openapi.yml
  format: yaml
  label: seQura Payment Receipts API
  slug: sequra-payment-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-payment-receipts-api-openapi.yml
- filename: sequra-pre-approvals-api-openapi.yml
  format: yaml
  label: seQura Pre Approvals API
  slug: sequra-pre-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-pre-approvals-api-openapi.yml
- filename: sequra-product-catalogue-api-openapi.yml
  format: yaml
  label: seQura Product Catalogue API
  slug: sequra-product-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-product-catalogue-api-openapi.yml
- filename: sequra-service-catalogue-api-openapi.yml
  format: yaml
  label: seQura Service Catalogue API
  slug: sequra-service-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-service-catalogue-api-openapi.yml
- filename: sequra-store-integrations-api-openapi.yml
  format: yaml
  label: seQura Store Integrations API
  slug: sequra-store-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-store-integrations-api-openapi.yml
- filename: sequra-subscriptions-api-openapi.yml
  format: yaml
  label: seQura Subscriptions API
  slug: sequra-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequra/openapi/sequra-subscriptions-api-openapi.yml
consequence_counts:
  physical: 10
  read: 24
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: seQura Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/orders/{id}/deliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/subscriptions/{id}/send_sms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /delivery_reports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /merchants/{merchant_ref}/orders/{order_ref_1}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /orders/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /orders/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{uuid}/form_deliveries
operation_count: 60
overview: 'seQura exposes 60 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 26 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: seQura
provider_slug: sequra
slug: sequra-agentic-access
source_filename: sequra-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sequra-checkout-api-openapi.yml, openapi/sequra-instore-api-openapi.yml, openapi/sequra-post-checkout-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    acting: 36\n    connected: 24\n  by_consequence:\n    physical: 10\n    read: 24\n    write: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /delivery_reports\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /merchants/credentials\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{merchant_ref}/credentials\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{merchant_ref}/payment_methods\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /orders/{order_id}/payment_methods\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{uuid}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{uuid}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{uuid}/form_deliveries\n  method: post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{uuid}/form_v2\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/catalogue_upload\n  method: post\n  operationId: publicUploadItems\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/catalogue_upload\n  method: get\n  operationId: publicGetItemsUploadStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/items\n  method: get\n  operationId: publicGetItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/items\n  method: post\n  operationId: publicCreateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/items/{id}\n  method: get\n  operationId: publicGetItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/items/{id}\n  method: patch\n  operationId: publicUpdateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/items/{id}\n  method: delete\n  operationId: publicDeleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/services\n  method: get\n  operationId: publicGetServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/services\n  method: post\n  operationId: publicCreateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/services/{id}\n  method: get\n  operationId: publicGetService\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/services/{id}\n  method: patch\n  operationId: publicUpdateService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/services/{id}\n  method: delete\n  operationId: publicDeleteService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/services_upload\n  method: post\n  operationId:\
  \ publicUploadServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/services_upload\n  method: get\n  operationId: publicGetServicesUploadStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/stores\n  method: get\n  operationId: publicListStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/stores\n  method: post\n  operationId: publicCreateStore\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/stores/{reference}\n  method: get\n  operationId: publicGetStore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/stores/{reference}\n  method: patch\n  operationId: publicUpdateStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/stores/{reference}\n  method: delete\n  operationId: publicDeleteStore\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/users\n  method: get\n  operationId: publicListUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/users\n  method: post\n  operationId: publicCreateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/users/{id}\n  method: get\n\
  \  operationId: publicGetUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/merchants/{merchant_reference}/users/{id}\n  method: patch\n  operationId: publicUpdateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/merchants/{merchant_reference}/users/{id}\n  method: delete\n  operationId: publicDeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/mx/colonies\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/orders\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/orders/{id}/cancel\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/orders/{id}/deliver\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/pre_approvals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/subscriptions/simulator\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/subscriptions/{id}/cancel\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}/cancel_products_change\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}/cart_items/{reference_uuid}/activate\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/subscriptions/{id}/invoices\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/subscriptions/{id}/payment_plan\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/subscriptions/{id}/replace\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}/send_sms\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{id}/warranty_event\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/subscriptions/{subscription_id}/box_deliveries\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /merchants/{merchant_id}/orders/{order_ref}/payments/{payment_id}/receipt\n  method: get\n  operationId: getPaymentReceipt\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{merchant_ref}/disbursements\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{merchant_ref}/disbursements/{disbursement_uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchants/{merchant_ref}/orders/{order_ref_1}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store_integrations\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store_integrations/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sequra/agentic-access/sequra-agentic-access.yml
summary_line: 60 operations · 36 acting
tags:
- Company
- Payments
- Buy Now Pay Later
- Installments
- E-Commerce
- Fintech
- Checkout
---
