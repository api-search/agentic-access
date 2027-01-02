---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 23
api_specs:
- filename: bujeti-assets-api-openapi.yml
  format: yaml
  label: Bujeti Assets API
  slug: bujeti-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-assets-api-openapi.yml
- filename: bujeti-balances-api-openapi.yml
  format: yaml
  label: Bujeti Balances API
  slug: bujeti-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-balances-api-openapi.yml
- filename: bujeti-beneficiaries-api-openapi.yml
  format: yaml
  label: Bujeti Beneficiaries API
  slug: bujeti-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-beneficiaries-api-openapi.yml
- filename: bujeti-budgets-api-openapi.yml
  format: yaml
  label: Bujeti Budgets API
  slug: bujeti-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-budgets-api-openapi.yml
- filename: bujeti-card-requests-api-openapi.yml
  format: yaml
  label: Bujeti Card Requests API
  slug: bujeti-card-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-card-requests-api-openapi.yml
- filename: bujeti-cards-api-openapi.yml
  format: yaml
  label: Bujeti Cards API
  slug: bujeti-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-cards-api-openapi.yml
- filename: bujeti-categories-api-openapi.yml
  format: yaml
  label: Bujeti Categories API
  slug: bujeti-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-categories-api-openapi.yml
- filename: bujeti-invoices-api-openapi.yml
  format: yaml
  label: Bujeti Invoices API
  slug: bujeti-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-invoices-api-openapi.yml
- filename: bujeti-quotes-api-openapi.yml
  format: yaml
  label: Bujeti Quotes API
  slug: bujeti-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-quotes-api-openapi.yml
- filename: bujeti-requests-api-openapi.yml
  format: yaml
  label: Bujeti Requests API
  slug: bujeti-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-requests-api-openapi.yml
- filename: bujeti-transactions-api-openapi.yml
  format: yaml
  label: Bujeti Transactions API
  slug: bujeti-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-transactions-api-openapi.yml
- filename: bujeti-vendors-api-openapi.yml
  format: yaml
  label: Bujeti Vendors API
  slug: bujeti-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bujeti/openapi/bujeti-vendors-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bujeti Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices
operation_count: 31
overview: 'Bujeti exposes 31 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bujeti
provider_slug: bujeti
slug: bujeti-agentic-access
source_filename: bujeti-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/bujeti-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 23\n    acting: 8\n  by_consequence:\n    read: 23\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - transactions.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{code}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - transactions.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{code}/assets\n  method: get\n  operationId: listTransactionAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - assets.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - categories.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: post\n  operationId: createCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - categories.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories/{code}\n  method: get\n  operationId:\
  \ getCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - categories.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vendors\n  method: get\n  operationId: listVendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - vendors.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vendors\n  method: post\n  operationId: createVendor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - vendors.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beneficiaries\n  method: get\n  operationId: listBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beneficiaries.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - assets.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{code}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - assets.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: post\n  operationId: createInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - invoices.write\n    audience: null\n    token:\n \
  \     max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{code}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - invoices.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: get\n  operationId: listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - quotes.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{code}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - quotes.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /budgets\n  method: get\n  operationId: listBudgets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - budgets.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /budgets\n  method: post\n  operationId: createBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - budgets.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /budgets/group\n  method: post\n  operationId: createBudgetGroup\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - budgets.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /budgets/{code}\n  method: get\n  operationId: getBudget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - budgets.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balances\n  method: get\n  operationId: listBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - balances.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balances/{code}\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - balances.read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /cards\n  method: get\n  operationId: listCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cards.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{code}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - cards.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests\n  method: get\n  operationId: listRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - requests.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests\n  method: post\n  operationId: createRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - requests.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{code}\n  method: get\n  operationId: getRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - requests.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /card-requests\n  method: get\n  operationId: listCardRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - card-requests.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /card-requests\n  method: post\n  operationId: createCardRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - card-requests.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /card-requests/{code}\n  method: get\n  operationId: getCardRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - card-requests.read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bujeti/agentic-access/bujeti-agentic-access.yml
summary_line: 31 operations · 8 acting
tags:
- Company
- Finance
- African Business
- Expense Management
- Corporate Cards
---
