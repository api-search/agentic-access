---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 17
api_specs:
- filename: datavance-com-au-approvals-api-openapi.yml
  format: yaml
  label: DataVance Approvals API
  slug: datavance-com-au-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-approvals-api-openapi.yml
- filename: datavance-com-au-e-invoice-validation-api-openapi.yml
  format: yaml
  label: DataVance e-Invoice Validation API
  slug: datavance-com-au-e-invoice-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-e-invoice-validation-api-openapi.yml
- filename: datavance-com-au-erp-export-api-openapi.yml
  format: yaml
  label: DataVance ERP Export API
  slug: datavance-com-au-erp-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-erp-export-api-openapi.yml
- filename: datavance-com-au-peppol-participant-lookup-api-openapi.yml
  format: yaml
  label: DataVance Peppol Participant Lookup API
  slug: datavance-com-au-peppol-participant-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-peppol-participant-lookup-api-openapi.yml
- filename: datavance-com-au-purchase-orders-receipts-api-openapi.yml
  format: yaml
  label: DataVance Purchase Orders & Receipts API
  slug: datavance-com-au-purchase-orders-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-purchase-orders-receipts-api-openapi.yml
- filename: datavance-com-au-receipts-api-openapi.yml
  format: yaml
  label: DataVance Receipts API
  slug: datavance-com-au-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-receipts-api-openapi.yml
- filename: datavance-com-au-tax-validation-api-openapi.yml
  format: yaml
  label: DataVance Tax Validation API
  slug: datavance-com-au-tax-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-tax-validation-api-openapi.yml
- filename: datavance-com-au-usage-metrics-api-openapi.yml
  format: yaml
  label: DataVance Usage & Metrics API
  slug: datavance-com-au-usage-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-usage-metrics-api-openapi.yml
- filename: datavance-com-au-vendors-api-openapi.yml
  format: yaml
  label: DataVance Vendors API
  slug: datavance-com-au-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-vendors-api-openapi.yml
- filename: datavance-com-au-webhooks-api-openapi.yml
  format: yaml
  label: DataVance Webhooks API
  slug: datavance-com-au-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-webhooks-api-openapi.yml
- filename: datavance-com-au-invoices-api-openapi.yml
  format: yaml
  label: DataVance Invoices API
  slug: datavance-com-au-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datavance-com-au/openapi/datavance-com-au-invoices-api-openapi.yml
consequence_counts:
  physical: 12
  read: 17
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DataVance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/fingerprints/{fingerprint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/goods-receipts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/invoices/{invoice_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoice_id}/approvals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoice_id}/approvals/decisions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoice_id}/exports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoice_id}/resolution
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/matches
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase-orders
operation_count: 35
overview: 'DataVance exposes 35 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 6 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DataVance
provider_slug: datavance-com-au
slug: datavance-com-au-agentic-access
source_filename: datavance-com-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/datavance-com-au-dvap-duplicate-check-openapi.yml, openapi/datavance-com-au-dvap-fraud-screen-openapi.yml,\n  openapi/datavance-com-au-dvap-openapi.yml, openapi/datavance-com-au-dvap-po-match-openapi.yml,\n  openapi/datavance-com-au-dvei-openapi.yml, openapi/datavance-com-au-dvex-openapi.yml, openapi/datavance-com-au-dvtx-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 18\n    connected: 17\n  by_consequence:\n    physical: 12\n    read: 17\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/checks\n  method: post\n  operationId: duplicateCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fingerprints\n  method: get\n  operationId: listDuplicateFingerprints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fingerprints/{fingerprint_id}\n  method: delete\n  operationId: deleteDuplicateFingerprint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checks\n  method: post\n  operationId: fraudCheck\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices\n  method: post\n  operationId: processInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoice-validations\n  method: post\n  operationId: validateInvoice\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{invoice_id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{invoice_id}\n  method: patch\n  operationId: correctInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{invoice_id}/events\n  method: get\n  operationId: getInvoiceAuditTrail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/invoices/{invoice_id}/resolution\n  method: post\n  operationId: resolveInvoiceException\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{invoice_id}/approvals\n  method: post\n  operationId: startApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{invoice_id}/approvals/decisions\n  method: post\n  operationId: decideApproval\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/{invoice_id}/exports\n  method: post\n  operationId: exportInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase-orders\n  method: post\n  operationId: createPurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/goods-receipts\n  method: post\n  operationId: createGoodsReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vendors\n  method: post\n  operationId: registerVendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/vendors\n  method: get\n  operationId: listVendors\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vendors/{vendor_id}\n  method: delete\n  operationId: deleteVendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/webhooks/{webhook_id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}/tests\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n \
  \ method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accuracy\n  method: get\n  operationId: getPublishedAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statistics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matches\n  method: post\n  operationId: matchInvoiceToPurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/validations\n  method: post\n  operationId: validateEInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rules\n  method: get\n  operationId: listRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants\n  method: get\n  operationId: lookupPeppolParticipant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts\n  method: post\n  operationId: processReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/abn-validations\n  method: post\n  operationId: validateAbn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/acn-validations\n  method: post\n  operationId: validateAcn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/abn-searches\n  method: post\n  operationId: searchAbnByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/datavance-com-au/agentic-access/datavance-com-au-agentic-access.yml
summary_line: 35 operations · 18 acting
tags:
- Company
- Invoices
- Accounts Payable
- Receipts
- Expenses
- E-Invoicing
- Peppol
- ABN Validation
- Fraud Prevention
- Australia
---
