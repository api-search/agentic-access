---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 16
api_specs:
- filename: galaxyunit-app-actions-api-openapi.yml
  format: yaml
  label: Galaxy Unit Actions API
  slug: galaxyunit-app-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-actions-api-openapi.yml
- filename: galaxyunit-app-business-api-openapi.yml
  format: yaml
  label: Galaxy Unit Business API
  slug: galaxyunit-app-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-business-api-openapi.yml
- filename: galaxyunit-app-contacts-api-openapi.yml
  format: yaml
  label: Galaxy Unit Contacts API
  slug: galaxyunit-app-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-contacts-api-openapi.yml
- filename: galaxyunit-app-estimate-api-openapi.yml
  format: yaml
  label: Galaxy Unit Estimate API
  slug: galaxyunit-app-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-estimate-api-openapi.yml
- filename: galaxyunit-app-events-api-openapi.yml
  format: yaml
  label: Galaxy Unit Events API
  slug: galaxyunit-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-events-api-openapi.yml
- filename: galaxyunit-app-expenses-api-openapi.yml
  format: yaml
  label: Galaxy Unit Expenses API
  slug: galaxyunit-app-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-expenses-api-openapi.yml
- filename: galaxyunit-app-invoices-api-openapi.yml
  format: yaml
  label: Galaxy Unit Invoices API
  slug: galaxyunit-app-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-invoices-api-openapi.yml
- filename: galaxyunit-app-jobs-api-openapi.yml
  format: yaml
  label: Galaxy Unit Jobs API
  slug: galaxyunit-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-jobs-api-openapi.yml
- filename: galaxyunit-app-me-api-openapi.yml
  format: yaml
  label: Galaxy Unit Me API
  slug: galaxyunit-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-me-api-openapi.yml
- filename: galaxyunit-app-quotes-api-openapi.yml
  format: yaml
  label: Galaxy Unit Quotes API
  slug: galaxyunit-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxyunit-app/openapi/galaxyunit-app-quotes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Galaxy Unit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/invoices
operation_count: 23
overview: 'Galaxy Unit exposes 23 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Galaxy Unit
provider_slug: galaxyunit-app
slug: galaxyunit-app-agentic-access
source_filename: galaxyunit-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/galaxyunit-app-actions-api-openapi.yml, openapi/galaxyunit-app-business-api-openapi.yml,\n  openapi/galaxyunit-app-contacts-api-openapi.yml, openapi/galaxyunit-app-estimate-api-openapi.yml,\n  openapi/galaxyunit-app-events-api-openapi.yml, openapi/galaxyunit-app-expenses-api-openapi.yml,\n  openapi/galaxyunit-app-invoices-api-openapi.yml, openapi/galaxyunit-app-jobs-api-openapi.yml,\n  openapi/galaxyunit-app-me-api-openapi.yml, openapi/galaxyunit-app-quotes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 16\n    acting: 7\n  by_consequence:\n    read: 16\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /api/v1/actions/{id}\n  method: get\n  operationId: actionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business/summary\n  method: get\n  operationId: businessSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/business/money\n  method: get\n  operationId: businessMoney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n  method: get\n  operationId: contactsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts\n  method: post\n  operationId: contactsCreate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/{id}\n  method: patch\n  operationId: contactsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/{id}\n  method: get\n  operationId: contactsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/estimate\n  method: post\n  operationId: estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/expenses\n  method: get\n  operationId: expensesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/expenses\n  method: post\n  operationId: expensesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/expenses/{id}\n  method: get\n  operationId: expensesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/invoices\n  method: get\n  operationId: invoicesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: post\n  operationId: invoicesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/invoices/{id}\n  method: get\n  operationId: invoicesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: jobsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: jobsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: patch\n  operationId: jobsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: jobsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId:\
  \ me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: get\n  operationId: quotesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes\n  method: post\n  operationId: quotesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/{id}\n  method: get\n  operationId: quotesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/galaxyunit-app/agentic-access/galaxyunit-app-agentic-access.yml
summary_line: 23 operations · 7 acting
tags:
- Business
- Software-as-a-Service
- Service Industry
- Artificial Intelligence
---
