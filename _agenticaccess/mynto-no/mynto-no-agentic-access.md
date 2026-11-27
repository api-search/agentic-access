---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: mynto-no-bank-api-openapi.yml
  format: yaml
  label: Mynto Bank API
  slug: mynto-no-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-bank-api-openapi.yml
- filename: mynto-no-invoicing-api-openapi.yml
  format: yaml
  label: Mynto Invoicing API
  slug: mynto-no-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-invoicing-api-openapi.yml
- filename: mynto-no-ledger-api-openapi.yml
  format: yaml
  label: Mynto Ledger API
  slug: mynto-no-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-ledger-api-openapi.yml
- filename: mynto-no-webhooks-api-openapi.yml
  format: yaml
  label: Mynto Webhooks API
  slug: mynto-no-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynto-no/openapi/mynto-no-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mynto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{companyID}/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/companies/{companyID}/invoices/{invoiceID}/send
operation_count: 13
overview: 'Mynto exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mynto
provider_slug: mynto-no
slug: mynto-no-agentic-access
source_filename: mynto-no-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mynto-no-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies/{companyID}/accounts\n  method: get\n  operationId: GET:publicapi.ListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/bank-transactions\n  method: get\n  operationId: GET:publicapi.ListBankTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/customers\n  method: get\n  operationId: GET:publicapi.ListCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/customers\n  method: post\n  operationId: POST:publicapi.CreateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyID}/invoices\n  method: get\n  operationId: GET:publicapi.ListInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/invoices\n  method: post\n  operationId:\
  \ POST:publicapi.CreateInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyID}/invoices/{invoiceID}/send\n  method: post\n  operationId: POST:publicapi.SendInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyID}/journal\n  method: get\n  operationId: GET:publicapi.ListJournal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/trial-balance\n  method: get\n  operationId: GET:publicapi.GetTrialBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/webhooks\n  method: get\n  operationId: GET:webhooks.ListSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{companyID}/webhooks\n  method: post\n  operationId: POST:webhooks.CreateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyID}/webhooks/{subID}\n\
  \  method: delete\n  operationId: DELETE:webhooks.DeleteSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{companyID}/webhooks/{subID}/deliveries\n  method: get\n  operationId: GET:webhooks.ListDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mynto-no/agentic-access/mynto-no-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Company
- Accounting
- Automation
- Finance
- Software-as-a-Service
- Norway
---
