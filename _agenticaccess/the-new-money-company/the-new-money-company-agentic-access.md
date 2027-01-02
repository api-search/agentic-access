---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 13
api_specs:
- filename: the-new-money-company-cash-balances-api-openapi.yml
  format: yaml
  label: The New Money Company Cash Balances API
  slug: the-new-money-company-cash-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-cash-balances-api-openapi.yml
- filename: the-new-money-company-companies-entities-api-openapi.yml
  format: yaml
  label: The New Money Company Companies/Entities API
  slug: the-new-money-company-companies-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-companies-entities-api-openapi.yml
- filename: the-new-money-company-disbursements-api-openapi.yml
  format: yaml
  label: The New Money Company Disbursements API
  slug: the-new-money-company-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-disbursements-api-openapi.yml
- filename: the-new-money-company-invoices-api-openapi.yml
  format: yaml
  label: The New Money Company Invoices API
  slug: the-new-money-company-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-invoices-api-openapi.yml
- filename: the-new-money-company-orders-api-openapi.yml
  format: yaml
  label: The New Money Company Orders API
  slug: the-new-money-company-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-new-money-company/openapi/the-new-money-company-orders-api-openapi.yml
consequence_counts:
  physical: 8
  read: 13
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The New Money Company Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/accounts/{account_id}/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/cashbalances/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/orders/{order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/companies/{company_id}/orders/{order_id}/items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/orders/{order_id}/purchaseorders/buyer/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{company_id}/orders/{order_id}/{status}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoice_id}/markpaid/fromcashbalance
operation_count: 33
overview: 'The New Money Company exposes 33 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 12 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The New Money Company
provider_slug: the-new-money-company
slug: the-new-money-company-agentic-access
source_filename: the-new-money-company-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/the-new-money-company-new-money-company-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 13\n    acting: 20\n  by_consequence:\n    read: 13\n    write: 12\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies\n  method: get\n  operationId: ecb924e60ae49791879a43b79415e595\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: post\n  operationId: post_v1_companies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}\n  method: get\n  operationId: get_v1_companies_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}\n  method: put\n  operationId: put_v1_companies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/accounts/{account_id}/invoices\n  method: post\n  operationId: post_v1_invoices_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/cashbalances\n  method: get\n  operationId: get_v1_companies_id_cashbalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/cashbalances\n  method: post\n  operationId: post_v1_companies_id_cashbalances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/cashbalances/transfer\n  method: post\n  operationId: post_v1_companies_id_cashbalances_transfer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/cashbalances/{cash_balance_id}\n  method: get\n  operationId: get_v1_companies_id_cashbalances_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/cashbalances/{cash_balance_id}\n  method: put\n  operationId: put_v1_companies_id_cashbalances_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/companies/{company_id}/disbursements\n  method: get\n  operationId: get_v1_companies_id_disbursements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}\n  method: get\n  operationId: get_v1_companies_id_disbursements_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}\n  method: put\n  operationId: put_v1_companies_id_disbursements_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}\n\
  \  method: post\n  operationId: post_v1_companies_id_disbursements_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}\n  method: delete\n  operationId: delete_v1_companies_id_disbursements_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}/payees\n  method: post\n  operationId: post_v1_companies_id_disbursements_id_payees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}/payees/{payee_company_id}\n  method: delete\n  operationId: delete_v1_companies_id_disbursements_id_payees_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}/payees/{payee_company_id}\n  method: patch\n  operationId: patch_v1_companies_id_disbursements_id_payees_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}/run\n  method: post\n  operationId: post_v1_companies_id_disbursements_id_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/disbursements/{disbursement_id}/runs/past\n  method: get\n  operationId: get_v1_companies_id_disbursements_id_runs_past\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/documents\n  method: get\n  operationId: get_v1_companies_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/inviteuser\n  method: post\n  operationId: d8c5037edab2e7b136a11f223f96cce7\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/invoices\n  method: get\n  operationId: get_v1_companies_id_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/orders\n  method: get\n  operationId: get_v1_companies_id_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/orders\n  method:\
  \ post\n  operationId: post_v1_companies_id_orders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/orders/{order_id}\n  method: get\n  operationId: get_v1_companies_id_orders_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{company_id}/orders/{order_id}/cancel\n  method: post\n  operationId: post_v1_companies_id_orders_id_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/orders/{order_id}/items\n  method: patch\n  operationId: patch_v1_companies_id_orders_id_items\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/orders/{order_id}/purchaseorders/buyer/generate\n  method: post\n  operationId: post_v1_companies_id_orders_id_purchaseorders_buyer_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/orders/{order_id}/{status}\n  method: post\n  operationId: post_v1_companies_id_orders_id_status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}/users\n  method: get\n  operationId: get_v1_companies_id_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{invoice_id}\n  method: get\n  operationId: get_v1_invoices_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/invoices/{invoice_id}/markpaid/fromcashbalance\n  method: post\n  operationId: post_v1_invoices_id_markpaid_fromcashbalance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/the-new-money-company/agentic-access/the-new-money-company-agentic-access.yml
summary_line: 33 operations · 20 acting
tags:
- Trade Credit
- Global Payments
- Supply Chain Finance
- Invoicing
- Payouts
- Order Management
- Fintech
- Accounts Receivable
---
