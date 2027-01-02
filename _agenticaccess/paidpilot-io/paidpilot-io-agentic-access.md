---
acting_count: 6
action_class_counts:
  acting: 6
api_specs:
- filename: paidpilot-io-invoice-from-timesheet-api-openapi.yml
  format: yaml
  label: PaidPilot Invoice From Timesheet API
  slug: paidpilot-io-invoice-from-timesheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-invoice-from-timesheet-api-openapi.yml
- filename: paidpilot-io-invoice-pdf-api-openapi.yml
  format: yaml
  label: PaidPilot Invoice.pdf API
  slug: paidpilot-io-invoice-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-invoice-pdf-api-openapi.yml
- filename: paidpilot-io-late-fee-api-openapi.yml
  format: yaml
  label: PaidPilot Late Fee API
  slug: paidpilot-io-late-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-late-fee-api-openapi.yml
- filename: paidpilot-io-payment-terms-api-openapi.yml
  format: yaml
  label: PaidPilot Payment Terms API
  slug: paidpilot-io-payment-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-payment-terms-api-openapi.yml
- filename: paidpilot-io-receivables-report-api-openapi.yml
  format: yaml
  label: PaidPilot Receivables Report API
  slug: paidpilot-io-receivables-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-receivables-report-api-openapi.yml
- filename: paidpilot-io-reminder-draft-api-openapi.yml
  format: yaml
  label: PaidPilot Reminder Draft API
  slug: paidpilot-io-reminder-draft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidpilot-io/openapi/paidpilot-io-reminder-draft-api-openapi.yml
consequence_counts:
  physical: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PaidPilot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoice-from-timesheet
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoice.pdf
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/late-fee
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-terms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/receivables-report
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/reminder-draft
operation_count: 6
overview: 'PaidPilot exposes 6 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PaidPilot
provider_slug: paidpilot-io
slug: paidpilot-io-agentic-access
source_filename: paidpilot-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/paidpilot-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 6\n  by_consequence:\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/invoice.pdf\n  method: post\n  operationId: v1_invoice_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reminder-draft\n  method: post\n  operationId: v1_reminder_draft\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/late-fee\n  method: post\n  operationId: v1_late_fee\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-terms\n  method: post\n  operationId: v1_payment_terms\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoice-from-timesheet\n  method: post\n  operationId: v1_invoice_from_timesheet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receivables-report\n  method: post\n  operationId: v1_receivables_report\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/paidpilot-io/agentic-access/paidpilot-io-agentic-access.yml
summary_line: 6 operations · 6 acting
tags:
- Finance
- Invoicing
- No Sign Up
- Privacy
---
