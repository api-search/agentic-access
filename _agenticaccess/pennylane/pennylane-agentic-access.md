---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 33
api_specs:
- filename: pennylane-account-api-openapi.yml
  format: yaml
  label: Pennylane Account API
  slug: pennylane-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-account-api-openapi.yml
- filename: pennylane-accounting-exports-api-openapi.yml
  format: yaml
  label: Pennylane Accounting Exports API
  slug: pennylane-accounting-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-accounting-exports-api-openapi.yml
- filename: pennylane-bank-accounts-api-openapi.yml
  format: yaml
  label: Pennylane Bank Accounts API
  slug: pennylane-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-bank-accounts-api-openapi.yml
- filename: pennylane-billing-subscriptions-api-openapi.yml
  format: yaml
  label: Pennylane Billing Subscriptions API
  slug: pennylane-billing-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-billing-subscriptions-api-openapi.yml
- filename: pennylane-categories-api-openapi.yml
  format: yaml
  label: Pennylane Categories API
  slug: pennylane-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-categories-api-openapi.yml
- filename: pennylane-change-events-api-openapi.yml
  format: yaml
  label: Pennylane Change Events API
  slug: pennylane-change-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-change-events-api-openapi.yml
- filename: pennylane-customer-invoices-api-openapi.yml
  format: yaml
  label: Pennylane Customer Invoices API
  slug: pennylane-customer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-customer-invoices-api-openapi.yml
- filename: pennylane-customers-api-openapi.yml
  format: yaml
  label: Pennylane Customers API
  slug: pennylane-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-customers-api-openapi.yml
- filename: pennylane-e-invoicing-api-openapi.yml
  format: yaml
  label: Pennylane E-Invoicing API
  slug: pennylane-e-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-e-invoicing-api-openapi.yml
- filename: pennylane-file-attachments-api-openapi.yml
  format: yaml
  label: Pennylane File Attachments API
  slug: pennylane-file-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-file-attachments-api-openapi.yml
- filename: pennylane-journals-api-openapi.yml
  format: yaml
  label: Pennylane Journals API
  slug: pennylane-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-journals-api-openapi.yml
- filename: pennylane-ledger-accounts-api-openapi.yml
  format: yaml
  label: Pennylane Ledger Accounts API
  slug: pennylane-ledger-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-ledger-accounts-api-openapi.yml
- filename: pennylane-ledger-entries-api-openapi.yml
  format: yaml
  label: Pennylane Ledger Entries API
  slug: pennylane-ledger-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-ledger-entries-api-openapi.yml
- filename: pennylane-mandates-api-openapi.yml
  format: yaml
  label: Pennylane Mandates API
  slug: pennylane-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-mandates-api-openapi.yml
- filename: pennylane-products-api-openapi.yml
  format: yaml
  label: Pennylane Products API
  slug: pennylane-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-products-api-openapi.yml
- filename: pennylane-quotes-api-openapi.yml
  format: yaml
  label: Pennylane Quotes API
  slug: pennylane-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-quotes-api-openapi.yml
- filename: pennylane-supplier-invoices-api-openapi.yml
  format: yaml
  label: Pennylane Supplier Invoices API
  slug: pennylane-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-supplier-invoices-api-openapi.yml
- filename: pennylane-suppliers-api-openapi.yml
  format: yaml
  label: Pennylane Suppliers API
  slug: pennylane-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-suppliers-api-openapi.yml
- filename: pennylane-transactions-api-openapi.yml
  format: yaml
  label: Pennylane Transactions API
  slug: pennylane-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennylane/openapi/pennylane-transactions-api-openapi.yml
consequence_counts:
  physical: 10
  read: 33
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pennylane Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer_invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer_invoices/import
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /customer_invoices/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /customer_invoices/{id}/finalize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /customer_invoices/{id}/mark_as_paid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer_invoices/{id}/matched_transactions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customer_invoices/{id}/send_by_email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /supplier_invoices/import
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /supplier_invoices/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /supplier_invoices/{id}/validate_accounting
operation_count: 64
overview: 'Pennylane exposes 64 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 21 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pennylane
provider_slug: pennylane
slug: pennylane-agentic-access
source_filename: pennylane-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/pennylane-account-api-openapi.yml, openapi/pennylane-accounting-exports-api-openapi.yml,\n  openapi/pennylane-bank-accounts-api-openapi.yml, openapi/pennylane-billing-subscriptions-api-openapi.yml,\n  openapi/pennylane-categories-api-openapi.yml, openapi/pennylane-change-events-api-openapi.yml,\n  openapi/pennylane-customer-invoices-api-openapi.yml, openapi/pennylane-customers-api-openapi.yml,\n  openapi/pennylane-e-invoicing-api-openapi.yml, openapi/pennylane-file-attachments-api-openapi.yml,\n  openapi/pennylane-journals-api-openapi.yml, openapi/pennylane-ledger-accounts-api-openapi.yml,\n  openapi/pennylane-ledger-entries-api-openapi.yml, openapi/pennylane-mandates-api-openapi.yml,\n  openapi/pennylane-products-api-openapi.yml, openapi/pennylane-quotes-api-openapi.yml, openapi/pennylane-supplier-invoices-api-openapi.yml,\n  openapi/pennylane-suppliers-api-openapi.yml, openapi/pennylane-transactions-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    connected: 33\n    acting: 31\n  by_consequence:\n    read: 33\n    write: 21\n    physical: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/general_ledger\n  method: post\n  operationId: exportGeneralLedger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /exports/fec\n  method: post\n  operationId: exportFec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_accounts\n  method: get\n  operationId: getBankAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bank_accounts\n  method: post\n  operationId: postBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_accounts/{id}\n  method: get\n  operationId: getBankAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing_subscriptions\n  method: get\n  operationId: getBillingSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing_subscriptions\n  method: post\n  operationId: postBillingSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: post\n  operationId: postCategories\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /category_groups\n  method: get\n  operationId: getCategoryGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_invoices/changes\n  method: get\n  operationId: getCustomerInvoicesChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supplier_invoices/changes\n  method: get\n  operationId: getSupplierInvoicesChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_invoices\n\
  \  method: get\n  operationId: getCustomerInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_invoices\n  method: post\n  operationId: postCustomerInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_invoices/import\n  method: post\n  operationId: importCustomerInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /customer_invoices/{id}\n  method: get\n  operationId: getCustomerInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_invoices/{id}\n  method: put\n  operationId: updateCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_invoices/{id}/finalize\n  method: put\n  operationId: finalizeCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_invoices/{id}/mark_as_paid\n  method: put\n  operationId: markAsPaidCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_invoices/{id}/send_by_email\n  method: post\n  operationId: sendByEmailCustomerInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_invoices/{id}/matched_transactions\n\
  \  method: post\n  operationId: postCustomerInvoiceMatchedTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company_customers\n  method: post\n  operationId: postCompanyCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /individual_customers\n  method: post\n  operationId: postIndividualCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pa_registrations\n  method: get\n  operationId: getPaRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file_attachments\n  method: post\n  operationId: postFileAttachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journals\n  method: get\n  operationId: getJournals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /journals\n  method: post\n  operationId: postJournals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journals/{id}\n  method: get\n  operationId: getJournal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger_accounts\n  method: get\n  operationId: getLedgerAccounts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger_accounts\n  method: post\n  operationId: postLedgerAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger_accounts/{id}\n  method: get\n  operationId: getLedgerAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger_accounts/{id}\n  method: put\n  operationId: updateLedgerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /ledger_entries\n  method: get\n  operationId: getLedgerEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger_entries\n  method: post\n  operationId: postLedgerEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger_entries/{id}\n  method: get\n  operationId: getLedgerEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger_entries/{id}\n  method: put\n  operationId: putLedgerEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial_balance\n  method: get\n  operationId: getTrialBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiscal_years\n  method: get\n  operationId: getFiscalYears\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sepa_mandates\n  method: get\n  operationId: getSepaMandates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sepa_mandates\n  method: post\n  operationId: postSepaMandates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gocardless_mandates\n  method: get\n  operationId: getGocardlessMandates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: post\n  operationId: postProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}\n  method: get\n\
  \  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: put\n  operationId: putProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: get\n  operationId: listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: postQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{id}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supplier_invoices\n  method: get\n  operationId: getSupplierInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supplier_invoices/import\n  method: post\n  operationId: importSupplierInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /supplier_invoices/{id}\n  method: get\n  operationId: getSupplierInvoice\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supplier_invoices/{id}\n  method: put\n  operationId: putSupplierInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /supplier_invoices/{id}/validate_accounting\n  method: put\n  operationId: validateAccountingSupplierInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppliers\n\
  \  method: get\n  operationId: getSuppliers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers\n  method: post\n  operationId: postSupplier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppliers/{id}\n  method: get\n  operationId: getSupplier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers/{id}\n  method: put\n  operationId: putSupplier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: post\n  operationId: createTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/{id}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{id}\n  method: put\n  operationId: updateTransaction\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pennylane/agentic-access/pennylane-agentic-access.yml
summary_line: 64 operations · 31 acting
tags:
- Accounting
- Invoicing
- Fintech
- Financial Data
- Banking
- France
- Small Business
---
