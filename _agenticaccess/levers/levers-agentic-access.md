---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 10
api_specs:
- filename: levers-ai-features-api-openapi.yml
  format: yaml
  label: Levers AI Features API
  slug: levers-ai-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-ai-features-api-openapi.yml
- filename: levers-call-data-api-openapi.yml
  format: yaml
  label: Levers Call Data API
  slug: levers-call-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-call-data-api-openapi.yml
- filename: levers-contact-api-openapi.yml
  format: yaml
  label: Levers Contact API
  slug: levers-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-contact-api-openapi.yml
- filename: levers-invoice-api-openapi.yml
  format: yaml
  label: Levers Invoice API
  slug: levers-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-invoice-api-openapi.yml
- filename: levers-nhc-api-openapi.yml
  format: yaml
  label: Levers Nhc API
  slug: levers-nhc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-nhc-api-openapi.yml
- filename: levers-phone-calls-api-openapi.yml
  format: yaml
  label: Levers Phone Calls API
  slug: levers-phone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-phone-calls-api-openapi.yml
- filename: levers-public-api-openapi.yml
  format: yaml
  label: Levers Public API
  slug: levers-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/levers/openapi/levers-public-api-openapi.yml
consequence_counts:
  physical: 10
  read: 10
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Levers Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /invoice/attachment/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/attachment/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/create-update
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /invoice/payment/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /invoice/payment/{uuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /invoice/status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/{uuid}/payment
operation_count: 32
overview: 'Levers exposes 32 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 12 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Levers
provider_slug: levers
slug: levers-agentic-access
source_filename: levers-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/levers-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 22\n    connected: 10\n  by_consequence:\n    write: 12\n    read: 10\n    physical: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /contact\n  method: post\n  operationId: contact_create_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact\n  method: put\n  operationId: contact_update_contact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact\n  method: get\n  operationId: contact_get_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact\n  method: delete\n  operationId: contact_delete_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact/{uuid}\n  method: get\n  operationId: contact_get_contact_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /invoice\n  method: get\n  operationId: invoice_get_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice\n  method: post\n  operationId: invoice_create_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice\n  method: put\n  operationId: invoice_update_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /invoice\n  method: delete\n  operationId: invoice_delete_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/{uuid}\n  method: get\n  operationId: invoice_get_invoice_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/create-update\n  method: post\n  operationId: invoice_create_update_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/status\n  method: patch\n  operationId: invoice_update_status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/{uuid}/payment\n  method: post\n  operationId: invoice_create_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/payment/{uuid}\n  method: put\n  operationId:\
  \ invoice_update_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/payment/{uuid}\n  method: delete\n  operationId: invoice_delete_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/attachment/{uuid}\n  method: get\n  operationId: invoice_get_attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /invoice/attachment/{uuid}\n  method: delete\n  operationId: invoice_delete_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/attachment/{uuid}\n  method: post\n  operationId: invoice_upload_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/phone-calls/action/call\n  method: post\n  operationId: ai_features_call_contact\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/phone-calls/action/call-bulk\n  method: post\n  operationId: ai_features_call_contact_bulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/phone-calls/inbound/template\n  method: get\n  operationId: ai_features_resolve_inbound_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/kb/nhc/region\n  method: post\n  operationId: nhc_create_region\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/city\n  method: post\n  operationId: nhc_create_city\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/megaproject\n  method: post\n  operationId: nhc_create_megaproject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/project\n  method:\
  \ post\n  operationId: nhc_create_project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/salescenter\n  method: post\n  operationId: nhc_create_sales_center\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/offer\n  method: post\n  operationId: nhc_create_offer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /webhooks/kb/nhc/unit\n  method: post\n  operationId: nhc_create_unit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls/stats\n  method: get\n  operationId: getCallStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/stats\n  method: post\n  operationId: queryCallStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /calls\n  method: post\n  operationId: queryCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/levers/agentic-access/levers-agentic-access.yml
summary_line: 32 operations · 22 acting
tags:
- Company
- Accounts Receivable
- Collection
- B2B Payments
- Fintech
- Bank Reconciliation
- Webhook
- Artificial Intelligence
---
