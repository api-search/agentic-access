---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 14
api_specs:
- filename: anrok-customer-certificates-api-openapi.yml
  format: yaml
  label: Anrok Customer certificates API
  slug: anrok-customer-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-customer-certificates-api-openapi.yml
- filename: anrok-filings-api-openapi.yml
  format: yaml
  label: Anrok Filings API
  slug: anrok-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-filings-api-openapi.yml
- filename: anrok-product-mappings-api-openapi.yml
  format: yaml
  label: Anrok Product mappings API
  slug: anrok-product-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-product-mappings-api-openapi.yml
- filename: anrok-products-api-openapi.yml
  format: yaml
  label: Anrok Products API
  slug: anrok-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-products-api-openapi.yml
- filename: anrok-tax-id-validation-api-openapi.yml
  format: yaml
  label: Anrok Tax ID validation API
  slug: anrok-tax-id-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-tax-id-validation-api-openapi.yml
- filename: anrok-transactions-api-openapi.yml
  format: yaml
  label: Anrok Transactions API
  slug: anrok-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-transactions-api-openapi.yml
- filename: anrok-address-resolution-api-openapi.yml
  format: yaml
  label: Anrok Address resolution API
  slug: anrok-address-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-address-resolution-api-openapi.yml
- filename: anrok-customers-api-openapi.yml
  format: yaml
  label: Anrok Customers API
  slug: anrok-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-customers-api-openapi.yml
consequence_counts:
  read: 14
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Anrok Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Anrok exposes 26 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anrok
provider_slug: anrok
slug: anrok-agentic-access
source_filename: anrok-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/anrok-address-resolution-api-openapi.yml, openapi/anrok-customer-certificates-api-openapi.yml,\n  openapi/anrok-customers-api-openapi.yml, openapi/anrok-filings-api-openapi.yml, openapi/anrok-product-mappings-api-openapi.yml,\n  openapi/anrok-products-api-openapi.yml, openapi/anrok-tax-id-validation-api-openapi.yml, openapi/anrok-transactions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 12\n    connected: 14\n  by_consequence:\n    write: 12\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/seller/address/resolve\n  method: post\n  operationId: addressResolve\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/certificates/create\n  method: post\n  operationId: certificatesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/certificates/id:{certificateId}/archive\n  method: post\n  operationId: certificatesArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/certificates/id:{certificateId}/get\n\
  \  method: post\n  operationId: certificatesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/certificates/list\n  method: post\n  operationId: certificatesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/certificateRequests/create\n  method: post\n  operationId: certificateRequestsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/customers/create\n  method: post\n  operationId: customersCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/customers/id:{customerId}/get\n  method: post\n  operationId: customersGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/customers/list\n  method: post\n  operationId: customersList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/filings/list\n  method: post\n  operationId: filingsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/filings/id:{jurisId}/id:{jurisFilingId}/listTransactionIds\n  method: post\n  operationId: filingsListTransactionIds\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/filings/id:{jurisId}/id:{jurisFilingId}/listTransactionsWithConversionRates\n  method: post\n  operationId: filingsListTransactionsWithConversionRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/filings/id:{jurisId}/id:{jurisFilingId}/removeTransactions\n  method: post\n  operationId: filingsRemoveTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/integrations/id:{integrationId}/productIdMapping/list\n  method: post\n  operationId: productIdMappingsList\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/integrations/id:{integrationId}/productIdMapping/add\n  method: post\n  operationId: productIdMappingsAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/products/create\n  method: post\n  operationId: productsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/products/externalId:{externalId}/get\n  method: post\n  operationId: productsGet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/products/list\n  method: post\n  operationId: productsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/productTaxCategories/list\n  method: post\n  operationId: productTaxCategoriesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/taxId/validate\n  method: post\n  operationId: taxIdsValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/transactions/createOrUpdate\n  method: post\n  operationId: transactionsCreateOrUpdate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/transactions/createEphemeral\n  method: post\n  operationId: transactionsCreateEphemeral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/transactions/createNegation\n  method: post\n  operationId: transactionsCreateNegation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/seller/transactions/id:{transactionId}/get\n  method: post\n  operationId: transactionsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/seller/transactions/id:{transactionId}/void\n  method: post\n  operationId: transactionsVoid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seller/transactions/list\n  method: post\n  operationId: transactionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anrok/agentic-access/anrok-agentic-access.yml
summary_line: 26 operations · 12 acting
tags:
- Sales Tax
- VAT
- Tax Compliance
- Software-as-a-Service
- Fintech
- Tax Automation
- Nexus
- E-Invoicing
- Tax
---
