---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: retailready-authentication-api-openapi.yml
  format: yaml
  label: RetailReady Authentication API
  slug: retailready-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-authentication-api-openapi.yml
- filename: retailready-brands-api-openapi.yml
  format: yaml
  label: RetailReady Brands API
  slug: retailready-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-brands-api-openapi.yml
- filename: retailready-chargebacks-api-openapi.yml
  format: yaml
  label: RetailReady Chargebacks API
  slug: retailready-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-chargebacks-api-openapi.yml
- filename: retailready-documents-api-openapi.yml
  format: yaml
  label: RetailReady Documents API
  slug: retailready-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-documents-api-openapi.yml
- filename: retailready-facilities-api-openapi.yml
  format: yaml
  label: RetailReady Facilities API
  slug: retailready-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-facilities-api-openapi.yml
- filename: retailready-fintech-api-openapi.yml
  format: yaml
  label: RetailReady Fintech API
  slug: retailready-fintech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-fintech-api-openapi.yml
- filename: retailready-inventory-api-openapi.yml
  format: yaml
  label: RetailReady Inventory API
  slug: retailready-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-inventory-api-openapi.yml
- filename: retailready-item-master-api-openapi.yml
  format: yaml
  label: RetailReady Item Master API
  slug: retailready-item-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-item-master-api-openapi.yml
- filename: retailready-orders-api-openapi.yml
  format: yaml
  label: RetailReady Orders API
  slug: retailready-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-orders-api-openapi.yml
- filename: retailready-pos-reports-api-openapi.yml
  format: yaml
  label: RetailReady POS Reports API
  slug: retailready-pos-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-pos-reports-api-openapi.yml
- filename: retailready-retailers-api-openapi.yml
  format: yaml
  label: RetailReady Retailers API
  slug: retailready-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-retailers-api-openapi.yml
- filename: retailready-transactions-api-openapi.yml
  format: yaml
  label: RetailReady Transactions API
  slug: retailready-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retailready/openapi/retailready-transactions-api-openapi.yml
consequence_counts:
  physical: 7
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RetailReady Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/documents/bol/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/documents/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/inventory/brand
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/inventory/brand/{brand_id}/facility/{facility_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/orders/change-facility
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/create
operation_count: 21
overview: 'RetailReady exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 2 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RetailReady
provider_slug: retailready
slug: retailready-agentic-access
source_filename: retailready-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/retailready-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 9\n    connected: 12\n  by_consequence:\n    write: 2\n    read: 12\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth/token\n  method: post\n  operationId: authenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chargebacks\n  method: get\n  operationId: getChargebacks\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents/bol/{order_id}\n  method: post\n  operationId: attachBOLToAnOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/documents/{order_id}\n  method: post\n  operationId: attachDocumentsToAnOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user-facilities/v1/facilities\n\
  \  method: get\n  operationId: getFacilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brand/v1/facility/{facility_id}\n  method: get\n  operationId: getBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/retailer/v1/facility/{facility_id}?brand_id={brand_id}\n  method: get\n  operationId: getRetailers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/item-master\n  method: post\n  operationId: itemMaster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/orders/create\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/change-facility\n  method: put\n  operationId: changeFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: put\n  operationId: updateOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}\n  method: get\n  operationId: getOrderDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/analytics/table\n  method: get\n  operationId: getOrdersAnalyticsTableV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/orders/analytics/table/{facility_id}\n  method: get\n  operationId: getOrdersAnalyticsTableV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/compliance_report/binary/{order_id}\n\
  \  method: get\n  operationId: getComplianceReportBinary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inventory/brand/{brand_id}/facility/{facility_id}\n  method: post\n  operationId: sendInventoryAdvice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/inventory/brand\n  method: post\n  operationId: sendInventoryAdviceBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pos-reports\n  method: get\n  operationId: getPOSReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fintech/invoices\n  method: get\n  operationId: getFintechInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fintech/invoice-order-details\n  method: get\n  operationId: getFintechInvoiceOrderDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/retailready/agentic-access/retailready-agentic-access.yml
summary_line: 21 operations · 9 acting
tags:
- Company
- Retail
- Retail Compliance
- EDI
- Logistics
- Warehouse Management
- Chargebacks
- Supply Chain
---
