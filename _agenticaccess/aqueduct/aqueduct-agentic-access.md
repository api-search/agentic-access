---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 14
api_specs:
- filename: aqueduct-accountowner-api-openapi.yml
  format: yaml
  label: Aqueduct AccountOwner API
  slug: aqueduct-accountowner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-accountowner-api-openapi.yml
- filename: aqueduct-bill-api-openapi.yml
  format: yaml
  label: Aqueduct Bill API
  slug: aqueduct-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-bill-api-openapi.yml
- filename: aqueduct-invoice-api-openapi.yml
  format: yaml
  label: Aqueduct Invoice API
  slug: aqueduct-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-invoice-api-openapi.yml
- filename: aqueduct-pricemodel-api-openapi.yml
  format: yaml
  label: Aqueduct PriceModel API
  slug: aqueduct-pricemodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-pricemodel-api-openapi.yml
- filename: aqueduct-productpurchases-api-openapi.yml
  format: yaml
  label: Aqueduct ProductPurchases API
  slug: aqueduct-productpurchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-productpurchases-api-openapi.yml
- filename: aqueduct-products-api-openapi.yml
  format: yaml
  label: Aqueduct Products API
  slug: aqueduct-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-products-api-openapi.yml
- filename: aqueduct-provisioning-api-openapi.yml
  format: yaml
  label: Aqueduct Provisioning API
  slug: aqueduct-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-provisioning-api-openapi.yml
- filename: aqueduct-subscriptions-api-openapi.yml
  format: yaml
  label: Aqueduct Subscriptions API
  slug: aqueduct-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-subscriptions-api-openapi.yml
- filename: aqueduct-webhooks-api-openapi.yml
  format: yaml
  label: Aqueduct Webhooks API
  slug: aqueduct-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-webhooks-api-openapi.yml
- filename: aqueduct-invoice-line-item-api-openapi.yml
  format: yaml
  label: Aqueduct Invoice Line Item API
  slug: aqueduct-invoice-line-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aqueduct/openapi/aqueduct-invoice-line-item-api-openapi.yml
consequence_counts:
  physical: 9
  read: 14
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aqueduct Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bill
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billableEvents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoicelineitems/{lineItemId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /invoicelineitems/{lineItemId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/{invoiceId}/invoicelineitems
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/{invoiceId}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/{invoiceId}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices/{invoiceId}/void
operation_count: 32
overview: 'Aqueduct exposes 32 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 9 write, and 9 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aqueduct
provider_slug: aqueduct
slug: aqueduct-agentic-access
source_filename: aqueduct-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aqueduct-accountowner-api-openapi.yml, openapi/aqueduct-bill-api-openapi.yml,\n  openapi/aqueduct-invoice-api-openapi.yml, openapi/aqueduct-invoice-line-item-api-openapi.yml,\n  openapi/aqueduct-pricemodel-api-openapi.yml, openapi/aqueduct-productpurchases-api-openapi.yml,\n  openapi/aqueduct-products-api-openapi.yml, openapi/aqueduct-provisioning-api-openapi.yml,\n  openapi/aqueduct-subscriptions-api-openapi.yml, openapi/aqueduct-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 18\n    connected: 14\n  by_consequence:\n    write: 9\n    read: 14\n    physical: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /accountOwners\n\
  \  method: post\n  operationId: createAccountOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accountOwners\n  method: get\n  operationId: getAccountOwners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountOwners/{accountOwnerId}\n  method: get\n  operationId: getAccountOwner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountOwners/{accountOwnerId}\n  method: post\n  operationId: updateAccountOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accountOwners/{accountOwnerId}/customerPortal\n  method: post\n  operationId: createCustomerPortalLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bill\n  method: post\n  operationId: bill\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billableEvents\n  method: post\n  operationId: sendBillableEvents\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billableEvents\n  method: get\n  operationId: getBillableEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billableEvents\n  method: delete\n  operationId: deleteBillableEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices\n  method: post\n  operationId: createInvoice\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices\n  method: get\n  operationId: getInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{invoiceId}/invoicelineitems\n  method: post\n  operationId: createInvoiceLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoiceId}/send\n  method: post\n\
  \  operationId: sendInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoiceId}/refund\n  method: post\n  operationId: refundInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoiceId}/void\n  method: post\n  operationId: voidInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoiceId}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoicelineitems/{lineItemId}\n  method: post\n  operationId: updateInvoiceLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoicelineitems/{lineItemId}\n  method: delete\n  operationId: deleteInvoiceLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricemodels\n  method: post\n  operationId: createPriceModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricemodels\n  method: get\n  operationId: listPriceModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricemodels/{pricemodelId}\n  method: get\n  operationId: getPricemodelsByPricemodelId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricemodels/{pricemodelId}/preview\n  method: post\n  operationId: postPricemodelsByPricemodelIdPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /productpurchases\n  method: get\n  operationId: getProductPurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{productId}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /provisioning/{provisioningId}\n  method: get\n  operationId: getProvisioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions\n  method: get\n  operationId: getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}\n  method: get\n  operationId: getSubscriptionsBySubscriptionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}\n  method: post\n  operationId: updateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}\n  method: delete\n  operationId: deleteSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhookendpoints\n  method: post\n  operationId: createwebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhookendpoints\n  method: get\n  operationId: listwebhooks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aqueduct/agentic-access/aqueduct-agentic-access.yml
summary_line: 32 operations · 18 acting
tags:
- Company
- Fintech
- Billing
- Invoicing
- Metering
- Usage-Based
- Subscription
- Payments
---
