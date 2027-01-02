---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 11
api_specs:
- filename: sphinxhq-com-cases-api-openapi.yml
  format: yaml
  label: Sphinx Cases API
  slug: sphinxhq-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-cases-api-openapi.yml
- filename: sphinxhq-com-checks-api-openapi.yml
  format: yaml
  label: Sphinx Checks API
  slug: sphinxhq-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-checks-api-openapi.yml
- filename: sphinxhq-com-customers-api-openapi.yml
  format: yaml
  label: Sphinx Customers API
  slug: sphinxhq-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-customers-api-openapi.yml
- filename: sphinxhq-com-documents-api-openapi.yml
  format: yaml
  label: Sphinx Documents API
  slug: sphinxhq-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-documents-api-openapi.yml
- filename: sphinxhq-com-events-api-openapi.yml
  format: yaml
  label: Sphinx Events API
  slug: sphinxhq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-events-api-openapi.yml
- filename: sphinxhq-com-oauth-api-openapi.yml
  format: yaml
  label: Sphinx OAuth API
  slug: sphinxhq-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sphinxhq-com/openapi/sphinxhq-com-oauth-api-openapi.yml
consequence_counts:
  read: 11
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sphinx Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Sphinx exposes 35 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sphinx
provider_slug: sphinxhq-com
slug: sphinxhq-com-agentic-access
source_filename: sphinxhq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/sphinxhq-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 11\n    acting: 24\n  by_consequence:\n    read: 11\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /api/cases/\n  method: get\n  operationId: cases_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/\n  method: post\n  operationId: cases_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/\n  method: get\n  operationId: cases_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/\n  method: patch\n  operationId: cases_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/\n  method: delete\n  operationId: cases_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/cases/{id}/pdf/\n  method: get\n  operationId: cases_pdf_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cases/{id}/start/\n  method: post\n  operationId: cases_start_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/{id}/sync/\n  method: post\n  operationId: cases_sync_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/bulk-create/\n  method: post\n  operationId:\
  \ cases_bulk_create_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/bulk-delete/\n  method: post\n  operationId: cases_bulk_delete_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cases/bulk-update/\n  method: post\n  operationId: cases_bulk_update_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/checks/\n  method: get\n  operationId: checks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checks/\n  method: post\n  operationId: checks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checks/{id}/\n  method: get\n  operationId: checks_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checks/{id}/\n  method: patch\n  operationId: checks_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checks/{id}/\n  method: delete\n  operationId: checks_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checks/bulk-create/\n  method: post\n  operationId: checks_bulk_create_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checks/bulk-delete/\n  method: post\n  operationId: checks_bulk_delete_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checks/bulk-update/\n  method: post\n  operationId: checks_bulk_update_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/\n  method: get\n  operationId: customers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customers/\n  method: post\n  operationId: customers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/{id}/\n  method: get\n  operationId: customers_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/customers/{id}/\n  method: delete\n  operationId: customers_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/bulk-create/\n  method: post\n  operationId: customers_bulk_create_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/bulk-delete/\n  method: post\n  operationId: customers_bulk_delete_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/bulk-update/\n  method: post\n  operationId: customers_bulk_update_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/update/\n  method: post\n  operationId: customers_update_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/customers/update/\n  method: patch\n  operationId: customers_update_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/documents/\n  method: get\n  operationId: documents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents/\n  method: post\n  operationId: documents_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/documents/{id}/\n  method: get\n  operationId: documents_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/documents/{id}/\n  method: delete\n  operationId: documents_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events/\n  method: get\n  operationId: events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{id}/\n\
  \  method: get\n  operationId: events_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/token/\n  method: post\n  operationId: oauth_token_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sphinxhq-com/agentic-access/sphinxhq-com-agentic-access.yml
summary_line: 35 operations · 24 acting
tags:
- Company
- Compliance
- Financial Crime
- KYC
- KYB
- AI Agents
- Fintech
- Sanctions Screening
- Fraud Prevention
---
