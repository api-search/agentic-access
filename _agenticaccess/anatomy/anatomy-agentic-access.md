---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 30
api_specs:
- filename: anatomy-authentication-api-openapi.yml
  format: yaml
  label: Anatomy Authentication API
  slug: anatomy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-authentication-api-openapi.yml
- filename: anatomy-bank-applications-api-openapi.yml
  format: yaml
  label: Anatomy Bank Applications API
  slug: anatomy-bank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-bank-applications-api-openapi.yml
- filename: anatomy-businesses-api-openapi.yml
  format: yaml
  label: Anatomy Businesses API
  slug: anatomy-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-businesses-api-openapi.yml
- filename: anatomy-checks-api-openapi.yml
  format: yaml
  label: Anatomy Checks API
  slug: anatomy-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-checks-api-openapi.yml
- filename: anatomy-deposits-api-openapi.yml
  format: yaml
  label: Anatomy Deposits API
  slug: anatomy-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-deposits-api-openapi.yml
- filename: anatomy-document-sets-api-openapi.yml
  format: yaml
  label: Anatomy Document Sets API
  slug: anatomy-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-document-sets-api-openapi.yml
- filename: anatomy-documents-api-openapi.yml
  format: yaml
  label: Anatomy Documents API
  slug: anatomy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-documents-api-openapi.yml
- filename: anatomy-patient-payments-api-openapi.yml
  format: yaml
  label: Anatomy Patient payments API
  slug: anatomy-patient-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-patient-payments-api-openapi.yml
- filename: anatomy-received-payments-api-openapi.yml
  format: yaml
  label: Anatomy Received payments API
  slug: anatomy-received-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-received-payments-api-openapi.yml
- filename: anatomy-remit-claims-api-openapi.yml
  format: yaml
  label: Anatomy Remit claims API
  slug: anatomy-remit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remit-claims-api-openapi.yml
- filename: anatomy-remits-api-openapi.yml
  format: yaml
  label: Anatomy Remits API
  slug: anatomy-remits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remits-api-openapi.yml
- filename: anatomy-tasks-api-openapi.yml
  format: yaml
  label: Anatomy Tasks API
  slug: anatomy-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-tasks-api-openapi.yml
- filename: anatomy-users-api-openapi.yml
  format: yaml
  label: Anatomy Users API
  slug: anatomy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-users-api-openapi.yml
- filename: anatomy-webhooks-api-openapi.yml
  format: yaml
  label: Anatomy Webhooks API
  slug: anatomy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 30
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Anatomy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/match
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/match
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/not-a-match
operation_count: 43
overview: 'Anatomy exposes 43 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 10 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anatomy
provider_slug: anatomy
slug: anatomy-agentic-access
source_filename: anatomy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/anatomy-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 30\n    acting: 13\n  by_consequence:\n    read: 30\n    write: 10\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/businesses/{business_id}/bank-applications\n  method: get\n  operationId: get_bank_applications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/token\n  method: post\n  operationId: create_access_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses\n  method: post\n  operationId: create_business\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses\n  method: get\n  operationId: list_businesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}\n  method: get\n  operationId: get_business\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/users\n  method:\
  \ get\n  operationId: list_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/users\n  method: post\n  operationId: create_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/users/{user_id}\n  method: delete\n  operationId: remove_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/users/{user_id}/reinvitations\n  method:\
  \ post\n  operationId: reinvite_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/deposits\n  method: get\n  operationId: list_deposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/deposits/{deposit_id}\n  method: get\n  operationId: get_deposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/deposits/{deposit_id}/received-payments\n  method: get\n  operationId: list_deposit_received_payments\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/received-payments\n  method: get\n  operationId: list_received_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/received-payments/{received_payment_id}\n  method: get\n  operationId: get_received_payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/remits\n  method: get\n  operationId: list_remits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/remits/{remit_id}\n  method: get\n  operationId: get_remit\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/remits/{remit_id}/claims\n  method: get\n  operationId: list_remit_claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/remits/{remit_id}/835\n  method: get\n  operationId: get_remit_835\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/remits/{remit_id}/835.pdf\n  method: get\n  operationId: get_remit_835_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/match\n  method: put\n  operationId: match_received_payment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/match\n  method: delete\n  operationId: unmatch_received_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/received-payments/{received_payment_id}/not-a-match\n  method: post\n  operationId: mark_received_payment_not_a_match\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/remits/{remit_id}/post\n  method: post\n  operationId: post_remit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/remits/{remit_id}/unpost\n  method: post\n  operationId: unpost_remit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/remits/post\n  method: post\n  operationId: post_remits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/patient-payments\n  method: get\n  operationId: list_patient_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/patient-payments/{patient_payment_id}\n  method: get\n  operationId: get_patient_payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/patient-payments/{patient_payment_id}/835\n\
  \  method: get\n  operationId: get_patient_payment_835\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/document-sets\n  method: get\n  operationId: list_document_sets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/document-sets\n  method: post\n  operationId: create_document_set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{business_id}/document-sets/{document_set_id}\n  method: get\n  operationId: get_document_set\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/document-sets/{document_set_id}/documents\n  method: get\n  operationId: list_document_set_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/document-sets/{document_set_id}/file\n  method: get\n  operationId: get_document_set_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/documents\n  method: get\n  operationId: list_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/documents/{document_id}\n  method: get\n  operationId: get_document\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/documents/{document_id}/pages\n  method: get\n  operationId: list_document_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/documents/{document_id}/pdf\n  method: get\n  operationId: get_document_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/checks\n  method: get\n  operationId: list_checks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/checks/{check_id}\n  method: get\n  operationId: get_check\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/tasks\n  method: get\n  operationId: list_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/tasks/{task_id}\n  method: get\n  operationId: get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{business_id}/tasks/{task_id}\n  method: patch\n  operationId: update_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/webhook-event-types\n  method: get\n  operationId: list_webhook_event_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anatomy/agentic-access/anatomy-agentic-access.yml
summary_line: 43 operations · 13 acting
tags:
- Company
- Healthcare
- Fintech
- Revenue Cycle Management
- Reconciliation
- Payments
- Medical Billing
---
