---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 21
api_specs:
- filename: ontop-authentication-api-openapi.yml
  format: yaml
  label: Ontop Authentication API
  slug: ontop-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-authentication-api-openapi.yml
- filename: ontop-client-wallet-api-openapi.yml
  format: yaml
  label: Ontop Client Wallet API
  slug: ontop-client-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-client-wallet-api-openapi.yml
- filename: ontop-invoices-api-openapi.yml
  format: yaml
  label: Ontop Invoices API
  slug: ontop-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-invoices-api-openapi.yml
- filename: ontop-ontop-balance-api-openapi.yml
  format: yaml
  label: Ontop Ontop Balance API
  slug: ontop-ontop-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-ontop-balance-api-openapi.yml
- filename: ontop-paylist-api-openapi.yml
  format: yaml
  label: Ontop Paylist API
  slug: ontop-paylist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-paylist-api-openapi.yml
- filename: ontop-payments-api-openapi.yml
  format: yaml
  label: Ontop Payments API
  slug: ontop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-payments-api-openapi.yml
- filename: ontop-webhooks-api-openapi.yml
  format: yaml
  label: Ontop Webhooks API
  slug: ontop-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-webhooks-api-openapi.yml
- filename: ontop-worker-api-openapi.yml
  format: yaml
  label: Ontop Worker API
  slug: ontop-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ontop/openapi/ontop-worker-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ontop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bill-artifact/v1/client/invoices/download
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-agent/paylists
operation_count: 27
overview: 'Ontop exposes 27 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ontop
provider_slug: ontop
slug: ontop-agentic-access
source_filename: ontop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/ontop-api-openapi.yml, openapi/ontop-reports-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 21\n    acting: 6\n  by_consequence:\n    read: 21\n    write: 4\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /client-wallet/clients/100/wallet\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client-wallet/clients/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /contract/workers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contract/workers/inviteWorkersBulkLocked\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contract/workers/list\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-agent/paylists\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-agent/paylists/23\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-agent/paylists/23/payments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-agent/payments/231\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/clients\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /webhooks/clients\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/events\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bill-artifact/v1/client/invoices/download\n  method: post\n  operationId: downloadInvoicesBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bill-artifact/v1/client/invoices/downloadable\n\
  \  method: get\n  operationId: listDownloadableInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill-artifact/v1/invoices/{invoiceId}/download\n  method: get\n  operationId: downloadInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill-orchestrator/v1/invoice-items\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill-orchestrator/v1/payment-records\n  method: get\n  operationId: listPaymentRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill-orchestrator/v1/payment-records/report/download\n  method:\
  \ get\n  operationId: downloadPastPaymentsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill-orchestrator/v1/payment-records/{payinId}/items\n  method: get\n  operationId: getPaymentRecordDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bill/v1/bills/{billId}/summary\n  method: get\n  operationId: downloadBillSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /login/login/v2\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /payins-bff-server/prepaid-funds/balance\n  method: get\n  operationId: getOntopBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-payins/v1/clients/{clientId}/transactions/{payInId}/files\n  method: get\n  operationId: downloadProofOfPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-payins/v1/clients/{clientId}/transactions/{payInId}/receipts\n  method: get\n  operationId: downloadTopUpReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-payins/v1/transactions/ontop_balance\n  method: get\n  operationId: listBalanceTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-payins/v1/transactions/ontop_balance/csv\n  method: get\n  operationId: exportBalanceTransactionsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-payins/v1/transactions/{payinId}\n  method: get\n  operationId: trackPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ontop/agentic-access/ontop-agentic-access.yml
summary_line: 27 operations · 6 acting
tags:
- Company
- Payroll
- Contractor Payments
- Payouts
- Global Workforce
- Fintech
- Invoices
- Webhook
---
