---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 16
api_specs:
- filename: housecall-pro-companies-api-openapi.yml
  format: yaml
  label: Housecall Pro Companies API
  slug: housecall-pro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-companies-api-openapi.yml
- filename: housecall-pro-customers-api-openapi.yml
  format: yaml
  label: Housecall Pro Customers API
  slug: housecall-pro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-customers-api-openapi.yml
- filename: housecall-pro-employees-api-openapi.yml
  format: yaml
  label: Housecall Pro Employees API
  slug: housecall-pro-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-employees-api-openapi.yml
- filename: housecall-pro-estimates-api-openapi.yml
  format: yaml
  label: Housecall Pro Estimates API
  slug: housecall-pro-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-estimates-api-openapi.yml
- filename: housecall-pro-invoices-api-openapi.yml
  format: yaml
  label: Housecall Pro Invoices API
  slug: housecall-pro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-invoices-api-openapi.yml
- filename: housecall-pro-jobs-api-openapi.yml
  format: yaml
  label: Housecall Pro Jobs API
  slug: housecall-pro-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-jobs-api-openapi.yml
- filename: housecall-pro-leads-api-openapi.yml
  format: yaml
  label: Housecall Pro Leads API
  slug: housecall-pro-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-leads-api-openapi.yml
- filename: housecall-pro-line-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Line Items API
  slug: housecall-pro-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-line-items-api-openapi.yml
- filename: housecall-pro-payments-api-openapi.yml
  format: yaml
  label: Housecall Pro Payments API
  slug: housecall-pro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-payments-api-openapi.yml
- filename: housecall-pro-schedule-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Schedule Items API
  slug: housecall-pro-schedule-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-schedule-items-api-openapi.yml
- filename: housecall-pro-webhooks-api-openapi.yml
  format: yaml
  label: Housecall Pro Webhooks API
  slug: housecall-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Housecall Pro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoices
operation_count: 28
overview: 'Housecall Pro exposes 28 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Housecall Pro
provider_slug: housecall-pro
slug: housecall-pro-agentic-access
source_filename: housecall-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/housecall-pro-companies-api-openapi.yml, openapi/housecall-pro-customers-api-openapi.yml,\n  openapi/housecall-pro-employees-api-openapi.yml, openapi/housecall-pro-estimates-api-openapi.yml,\n  openapi/housecall-pro-invoices-api-openapi.yml, openapi/housecall-pro-jobs-api-openapi.yml,\n  openapi/housecall-pro-leads-api-openapi.yml, openapi/housecall-pro-line-items-api-openapi.yml,\n  openapi/housecall-pro-payments-api-openapi.yml, openapi/housecall-pro-schedule-items-api-openapi.yml,\n  openapi/housecall-pro-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 16\n    acting: 12\n  by_consequence:\n    read: 16\n    write: 11\n\
  \    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}\n  method: put\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}\n  method: delete\n  operationId: deleteCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employees\n  method: get\n  operationId: listEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employees/{employee_id}\n\
  \  method: get\n  operationId: getEmployee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates\n  method: get\n  operationId: listEstimates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates\n  method: post\n  operationId: createEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estimates/{estimate_id}\n  method: get\n  operationId: getEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n\
  \  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: post\n  operationId: createInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoice_id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}\n  method: put\n  operationId: updateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}\n  method: delete\n  operationId: deleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads\n  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/line_items\n  method: get\n  operationId: listJobLineItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/line_items\n\
  \  method: post\n  operationId: createJobLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices/{invoice_id}/payments\n  method: get\n  operationId: listInvoicePayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/appointments\n  method: get\n  operationId: listJobAppointments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/housecall-pro/agentic-access/housecall-pro-agentic-access.yml
summary_line: 28 operations · 12 acting
tags:
- Home Services
- Field Service Management
- Scheduling
- Dispatching
- Invoicing
- Payments
- HVAC
- Plumbing
- Electrical
- Cleaning
- Landscaping
- Pest Control
- Software-as-a-Service
---
