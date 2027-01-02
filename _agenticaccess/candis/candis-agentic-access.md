---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 9
api_specs:
- filename: candis-core-data-api-openapi.yml
  format: yaml
  label: Candis Core Data API
  slug: candis-core-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-core-data-api-openapi.yml
- filename: candis-exports-api-openapi.yml
  format: yaml
  label: Candis Exports API
  slug: candis-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-exports-api-openapi.yml
- filename: candis-invoices-api-openapi.yml
  format: yaml
  label: Candis Invoices API
  slug: candis-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-invoices-api-openapi.yml
- filename: candis-organizations-api-openapi.yml
  format: yaml
  label: Candis Organizations API
  slug: candis-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-organizations-api-openapi.yml
- filename: candis-purchase-requests-api-openapi.yml
  format: yaml
  label: Candis Purchase Requests API
  slug: candis-purchase-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-purchase-requests-api-openapi.yml
- filename: candis-reimbursements-api-openapi.yml
  format: yaml
  label: Candis Reimbursements API
  slug: candis-reimbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/candis/openapi/candis-reimbursements-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Candis Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/organizations/{organizationId}/invoices/{id}
operation_count: 16
overview: 'Candis exposes 16 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Candis
provider_slug: candis
slug: candis-agentic-access
source_filename: candis-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/candis-core-data-api-openapi.yml, openapi/candis-exports-api-openapi.yml, openapi/candis-invoices-api-openapi.yml,\n  openapi/candis-organizations-api-openapi.yml, openapi/candis-purchase-requests-api-openapi.yml,\n  openapi/candis-reimbursements-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 7\n    connected: 9\n  by_consequence:\n    write: 6\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/organizations/{organizationId}/imports/cost-centers\n  method: post\n  operationId: createCostCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/imports/cost-centers\n  method: put\n  operationId: updateCostCenter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/imports/general-ledger-accounts\n  method: post\n  operationId: createGeneralLedgerAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/imports/general-ledger-accounts\n\
  \  method: put\n  operationId: updateGeneralLedgerAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/imports/{processId}\n  method: get\n  operationId: getImportLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/imports/additional-delivery-costs\n  method: put\n  operationId: updateAdditionalDeliveryCost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/organizations/{organizationId}/exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organizationId}/exports\n  method: get\n  operationId: getExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/files/{fileId}\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/exports/{exportId}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/exports/{exportId}/postings\n  method: get\n  operationId: getExportPostings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/invoices/{id}\n  method: put\n  operationId: updateInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/info\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/purchase-requests\n  method: get\n  operationId: listPurchaseRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organizationId}/reimbursement-items\n  method: get\n  operationId: listReimbursementItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/candis/agentic-access/candis-agentic-access.yml
summary_line: 16 operations · 7 acting
tags:
- Company
- Fintech
- Accounts Payable
- Spend Management
- Invoice Management
- Financial Process Automation
- Accounting
- DATEV
- OCR
- Germany
---
