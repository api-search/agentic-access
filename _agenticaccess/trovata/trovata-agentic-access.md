---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 23
api_specs:
- filename: trovata-payments-api-openapi.yml
  format: yaml
  label: Trovata Payments API
  slug: trovata-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-payments-api-openapi.yml
- filename: trovata-accounts-api-openapi.yml
  format: yaml
  label: Trovata Accounts API
  slug: trovata-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-accounts-api-openapi.yml
- filename: trovata-balances-api-openapi.yml
  format: yaml
  label: Trovata Balances API
  slug: trovata-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-balances-api-openapi.yml
- filename: trovata-exports-api-openapi.yml
  format: yaml
  label: Trovata Exports API
  slug: trovata-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-exports-api-openapi.yml
- filename: trovata-invoices-api-openapi.yml
  format: yaml
  label: Trovata Invoices API
  slug: trovata-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-invoices-api-openapi.yml
- filename: trovata-manual-institutions-api-openapi.yml
  format: yaml
  label: Trovata Manual Institutions API
  slug: trovata-manual-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-manual-institutions-api-openapi.yml
- filename: trovata-reconciliation-api-openapi.yml
  format: yaml
  label: Trovata Reconciliation API
  slug: trovata-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reconciliation-api-openapi.yml
- filename: trovata-reports-api-openapi.yml
  format: yaml
  label: Trovata Reports API
  slug: trovata-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-reports-api-openapi.yml
- filename: trovata-transactions-api-openapi.yml
  format: yaml
  label: Trovata Transactions API
  slug: trovata-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trovata/openapi/trovata-transactions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trovata Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments
operation_count: 25
overview: 'Trovata exposes 25 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trovata
provider_slug: trovata
slug: trovata-agentic-access
source_filename: trovata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/trovata-developer-api-openapi.yml, openapi/trovata-payments-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 23\n    acting: 2\n  by_consequence:\n    read: 23\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /data/v1/accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/accounts\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/accounts/balances/historical\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/accounts/balances/historical/analysis\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/accounts/tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/filters\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/institutions/manual\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/invoices\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/invoices/analysis\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/invoices/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/reports/overview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/reports/recon\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/reports/recon/{reconId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/reports/{reportId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/tags\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/transactions\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/transactions-deleted\n  method: post\n  operationId: get-deleted-transactions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/v1/transactions/analysis\n  method: get\n  operationId: getAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/transactions/lookup\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/v1/transactions/summary\n  method: get\n  operationId: summaryTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/transactions\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: post\n  operationId: postPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trovata/agentic-access/trovata-agentic-access.yml
summary_line: 25 operations · 2 acting
tags:
- Finance
- Treasury
- Cash Management
- API Platform
- Fintech
---
