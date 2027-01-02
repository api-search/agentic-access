---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 17
api_specs:
- filename: rezora-io-agents-api-openapi.yml
  format: yaml
  label: Rezora IO Agents API
  slug: rezora-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-agents-api-openapi.yml
- filename: rezora-io-appointments-calls-api-openapi.yml
  format: yaml
  label: Rezora IO Appointments & Calls API
  slug: rezora-io-appointments-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-appointments-calls-api-openapi.yml
- filename: rezora-io-billing-credits-api-openapi.yml
  format: yaml
  label: Rezora IO Billing & Credits API
  slug: rezora-io-billing-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-billing-credits-api-openapi.yml
- filename: rezora-io-campaigns-api-openapi.yml
  format: yaml
  label: Rezora IO Campaigns API
  slug: rezora-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-campaigns-api-openapi.yml
- filename: rezora-io-contacts-api-openapi.yml
  format: yaml
  label: Rezora IO Contacts API
  slug: rezora-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezora-io/openapi/rezora-io-contacts-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Rezora IO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/campaigns/{id}/dispatch/
operation_count: 28
overview: 'Rezora IO exposes 28 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 10 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rezora IO
provider_slug: rezora-io
slug: rezora-io-agentic-access
source_filename: rezora-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/rezora-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 17\n    acting: 11\n  by_consequence:\n    read: 17\n    write: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/agents/{id}/\n  method: get\n  operationId: agents_get_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{id}/\n  method: delete\n  operationId: agents_archive_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/active/\n  method: get\n  operationId: agents_list_active\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/templates/\n  method: get\n  operationId: agents_list_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/templates/{id}/\n  method: get\n  operationId: agents_get_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/appointments/\n  method: get\n  operationId: appointments_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/credits/\n  method: get\n  operationId: billing_get_credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/transactions/\n  method: get\n  operationId: billing_list_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/transactions/{id}/receipt/\n  method: get\n  operationId: billing_get_transaction_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/\n  method: get\n  operationId: campaigns_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/campaigns/\n  method: post\n  operationId: campaigns_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{id}/\n  method: get\n  operationId: campaigns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}/dispatch/\n  method: post\n  operationId: campaigns_dispatch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\
  - path: /api/v1/campaigns/{id}/report/\n  method: get\n  operationId: campaigns_get_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{id}/status/\n  method: patch\n  operationId: campaigns_update_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/contact-attempts/{id}/\n  method: get\n  operationId: campaigns_get_contact_attempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/recordings/\n  method: get\n  operationId: campaigns_list_call_history\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/contacts/\n  method: get\n  operationId: contacts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/contacts/\n  method: post\n  operationId: contacts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/contacts/{id}/\n  method: get\n  operationId: contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/contacts/{id}/\n  method: patch\n  operationId:\
  \ contacts_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/contacts/{id}/\n  method: delete\n  operationId: contacts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/groups/\n  method: get\n  operationId: contacts_list_groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/groups/\n  method: post\n  operationId: contacts_create_group\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/groups/{id}/\n  method: get\n  operationId: contacts_get_group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/groups/{id}/\n  method: patch\n  operationId: contacts_partial_update_group\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/groups/{id}/\n  method: delete\n  operationId: contacts_delete_group\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts/import/\n  method: post\n  operationId: contacts_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rezora-io/agentic-access/rezora-io-agentic-access.yml
summary_line: 28 operations · 11 acting · 1 human-in-the-loop
tags:
- Company
- AI Voice Agents
- Real Estate
- Home Services
- Lead Qualification
- Appointment Scheduling
- Outbound Calling
- Y Combinator
---
