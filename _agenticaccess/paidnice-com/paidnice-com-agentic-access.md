---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 16
api_specs:
- filename: paidnice-com-action-api-openapi.yml
  format: yaml
  label: Paidnice Action API
  slug: paidnice-com-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-action-api-openapi.yml
- filename: paidnice-com-contact-api-openapi.yml
  format: yaml
  label: Paidnice Contact API
  slug: paidnice-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-contact-api-openapi.yml
- filename: paidnice-com-inbound-api-openapi.yml
  format: yaml
  label: Paidnice Inbound API
  slug: paidnice-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-inbound-api-openapi.yml
- filename: paidnice-com-invoice-api-openapi.yml
  format: yaml
  label: Paidnice Invoice API
  slug: paidnice-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-invoice-api-openapi.yml
- filename: paidnice-com-note-api-openapi.yml
  format: yaml
  label: Paidnice Note API
  slug: paidnice-com-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-note-api-openapi.yml
- filename: paidnice-com-organisation-api-openapi.yml
  format: yaml
  label: Paidnice Organisation API
  slug: paidnice-com-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-organisation-api-openapi.yml
- filename: paidnice-com-stripe-payment-api-openapi.yml
  format: yaml
  label: Paidnice Stripe Payment API
  slug: paidnice-com-stripe-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-stripe-payment-api-openapi.yml
- filename: paidnice-com-user-api-openapi.yml
  format: yaml
  label: Paidnice User API
  slug: paidnice-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paidnice-com/openapi/paidnice-com-user-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paidnice Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /invoice/{id}/assignee
operation_count: 19
overview: 'Paidnice exposes 19 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paidnice
provider_slug: paidnice-com
slug: paidnice-com-agentic-access
source_filename: paidnice-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/paidnice-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 16\n    acting: 3\n  by_consequence:\n    read: 16\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /actions\n  method: get\n  operationId: list_actions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: list_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId:\
  \ list_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{id}\n  method: get\n  operationId: get_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{id}/statement/pdf\n  method: get\n  operationId: get_contact_statement_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{id}/contact-persons\n  method: put\n  operationId: update_contact_persons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/{id}/policy-checks\n\
  \  method: get\n  operationId: check_contact_policies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{id}/assignee\n  method: put\n  operationId: update_contact_assignee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/sms\n  method: get\n  operationId: list_inbound_sms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbound/email\n  method: get\n  operationId: list_inbound_email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /invoices\n  method: get\n  operationId: list_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{id}\n  method: get\n  operationId: get_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{id}/pdf\n  method: get\n  operationId: get_invoice_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{id}/policy-checks\n  method: get\n  operationId: check_invoice_policies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{id}/assignee\n  method: put\n  operationId: update_invoice_assignee\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notes\n  method: get\n  operationId: list_notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation\n  method: get\n  operationId: get_organisation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation/summary\n  method: get\n  operationId: get_organisation_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stripe-payments\n  method: get\n  operationId:\
  \ list_stripe_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/paidnice-com/agentic-access/paidnice-com-agentic-access.yml
summary_line: 19 operations · 3 acting
tags:
- AR Automation
- Accounting
- Payments
- Artificial Intelligence
- Software-as-a-Service
---
