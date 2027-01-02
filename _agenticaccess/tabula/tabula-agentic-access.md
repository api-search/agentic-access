---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 22
api_specs:
- filename: tabula-auth-api-openapi.yml
  format: yaml
  label: Tabula Auth API
  slug: tabula-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-auth-api-openapi.yml
- filename: tabula-cash-books-api-openapi.yml
  format: yaml
  label: Tabula Cash books API
  slug: tabula-cash-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-cash-books-api-openapi.yml
- filename: tabula-customer-invoices-api-openapi.yml
  format: yaml
  label: Tabula Customer invoices API
  slug: tabula-customer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-customer-invoices-api-openapi.yml
- filename: tabula-documents-api-openapi.yml
  format: yaml
  label: Tabula Documents API
  slug: tabula-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-documents-api-openapi.yml
- filename: tabula-invoice-settings-api-openapi.yml
  format: yaml
  label: Tabula Invoice settings API
  slug: tabula-invoice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-invoice-settings-api-openapi.yml
- filename: tabula-payment-reminders-api-openapi.yml
  format: yaml
  label: Tabula Payment reminders API
  slug: tabula-payment-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-payment-reminders-api-openapi.yml
- filename: tabula-products-api-openapi.yml
  format: yaml
  label: Tabula Products API
  slug: tabula-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-products-api-openapi.yml
- filename: tabula-recurring-invoices-api-openapi.yml
  format: yaml
  label: Tabula Recurring invoices API
  slug: tabula-recurring-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-recurring-invoices-api-openapi.yml
- filename: tabula-sales-documents-api-openapi.yml
  format: yaml
  label: Tabula Sales documents API
  slug: tabula-sales-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-sales-documents-api-openapi.yml
consequence_counts:
  physical: 38
  read: 22
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tabula Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/customer-invoices/{invoiceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/customer-invoices/{invoiceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/credit-notes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/duplicate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/finalize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/mark-paid-privately
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/reopen
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/customer-invoices/{invoiceId}/storno
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/number-sequences/{documentType}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/outgoing-document-templates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/outgoing-document-templates/{templateId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/outgoing-document-templates/{templateId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/outgoing-document-templates/{templateId}/set-default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/outgoing-documents/{documentId}/attachments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/outgoing-documents/{documentId}/attachments/{attachmentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/outgoing-documents/{documentId}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/outgoing-invoice-settings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/outgoing-invoice-settings/logo
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/outgoing-invoice-settings/logo
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-reminder-automations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/payment-reminder-automations/{automationId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/payment-reminder-automations/{automationId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-reminders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/payment-reminders/{reminderId}
operation_count: 77
overview: 'Tabula exposes 77 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 17 write, and 38 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tabula
provider_slug: tabula
slug: tabula-agentic-access
source_filename: tabula-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tabula-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 22\n    acting: 55\n  by_consequence:\n    read: 22\n    write: 17\n    physical: 38\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth/keys/inspect\n  method: get\n  operationId: inspectApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:write\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: get\n  operationId: listUploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/{uploadId}\n  method: get\n  operationId: getUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/batches\n  method: post\n  operationId: createUploadBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /v1/uploads/batches/{batchId}\n  method: get\n  operationId: getUploadBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders/{folderId}\n  method: get\n  operationId: getFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/move\n  method: post\n  operationId: moveDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - documents:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/update\n  method: post\n  operationId: updateFolders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - folders:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cash-books\n  method: get\n  operationId: listCashBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cash-books:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/register-exports\n  method: post\n  operationId: createRegisterExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - cash-books:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/register-exports/{registerExportId}\n  method: get\n  operationId: getRegisterExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cash-books:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer-invoices\n  method: get\n  operationId: listCustomerInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer-invoices\n  method: post\n  operationId: createCustomerInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}\n  method: get\n  operationId: getCustomerInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer-invoices/{invoiceId}\n  method: patch\n  operationId: updateCustomerInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}\n\
  \  method: delete\n  operationId: deleteCustomerInvoiceDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/duplicate\n  method: post\n  operationId: duplicateCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/credit-notes\n  method: post\n  operationId:\
  \ createCustomerCreditNote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/finalize\n  method: post\n  operationId: finalizeCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/storno\n  method: post\n  operationId: stornoCustomerInvoice\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/mark-paid-privately\n  method: post\n  operationId: markCustomerInvoicePaidPrivately\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customer-invoices/{invoiceId}/reopen\n  method: post\n  operationId: reopenCustomerInvoice\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-documents/{documentId}/send\n  method: post\n  operationId: sendOutgoingDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-documents/{documentId}/attachments/{attachmentId}\n  method: delete\n  operationId: removeOutgoingDocumentAttachment\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-documents/{documentId}/attachments\n  method: post\n  operationId: attachOutgoingDocumentFile\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents\n  method: get\n  operationId: listSalesDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales-documents\n  method: post\n  operationId: createSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}\n  method: get\n  operationId: getSalesDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales-documents/{salesDocumentId}\n  method: patch\n  operationId: updateSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}\n  method: delete\n  operationId: deleteSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/duplicate\n  method: post\n  operationId: duplicateSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/revise\n  method: post\n  operationId: reviseSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/follow-ups\n  method: post\n  operationId: createFollowUpSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/customer-invoices\n  method: post\n  operationId:\
  \ createCustomerInvoiceFromSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/issue\n  method: post\n  operationId: issueSalesDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sales-documents/{salesDocumentId}/cancel\n  method: post\n  operationId: cancelSalesDocument\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-reminders\n  method: get\n  operationId: listPaymentReminders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-reminders\n  method: post\n  operationId: createPaymentReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/payment-reminders/{reminderId}\n  method: get\n  operationId: getPaymentReminder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-reminders/{reminderId}\n  method: patch\n  operationId: updatePaymentReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-reminders/{reminderId}\n  method: delete\n  operationId: deletePaymentReminder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-reminder-automations\n  method: post\n  operationId: createPaymentReminderAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-reminder-automations\n  method: get\n  operationId: listPaymentReminderAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/payment-reminder-automations/{automationId}\n  method: patch\n  operationId: updatePaymentReminderAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-reminder-automations/{automationId}\n  method: delete\n  operationId: deletePaymentReminderAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/recurring-invoices\n  method: get\n  operationId: listRecurringInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recurring-invoices\n  method: post\n  operationId: createRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}\n  method: get\n  operationId: getRecurringInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - outgoing-documents:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/recurring-invoices/{recurringInvoiceId}\n  method: patch\n  operationId: updateRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}\n  method: delete\n  operationId: deleteRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/recurring-invoices/{recurringInvoiceId}/duplicate\n  method: post\n  operationId: duplicateRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/activate\n  method: post\n  operationId: activateRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/pause\n\
  \  method: post\n  operationId: pauseRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/resume\n  method: post\n  operationId: resumeRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/cancel\n  method: post\n \
  \ operationId: cancelRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/issue\n  method: post\n  operationId: issueRecurringInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/reissue\n  method: post\n  operationId: reissueRecurringInvoicePeriods\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recurring-invoices/{recurringInvoiceId}/skip\n  method: post\n  operationId: skipRecurringInvoicePeriods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - outgoing-documents:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - products:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{productId}\n  method: patch\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/{productId}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/import\n  method: post\n  operationId: importProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-invoice-settings\n  method: get\n  operationId: getOutgoingInvoiceSettings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoice-settings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outgoing-invoice-settings\n  method: patch\n  operationId: patchOutgoingInvoiceSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-invoice-settings/logo\n  method: delete\n  operationId: removeInvoiceLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-invoice-settings/logo\n  method: post\n  operationId: setInvoiceLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/number-sequences/{documentType}\n  method: patch\n  operationId: updateNumberSequence\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-document-templates\n  method: post\n  operationId: createOutgoingDocumentTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-document-templates\n  method: get\n  operationId: listOutgoingDocumentTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoice-settings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outgoing-document-templates/{templateId}\n  method: patch\n  operationId: updateOutgoingDocumentTemplate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-document-templates/{templateId}\n  method: delete\n  operationId: deleteOutgoingDocumentTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outgoing-document-templates/{templateId}/set-default\n  method: post\n  operationId: setDefaultOutgoingDocumentTemplate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    scope:\n    - invoice-settings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/number-sequences\n  method: get\n  operationId: listNumberSequences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoice-settings:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tabula/agentic-access/tabula-agentic-access.yml
summary_line: 77 operations · 55 acting
tags:
- Company
- Accounting
- Bookkeeping
- E-Invoicing
- Invoicing
- Tax
- Artificial Intelligence
- Germany
- DATEV
---
