---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 11
api_specs:
- filename: saturnos-com-accounts-api-openapi.yml
  format: yaml
  label: Saturn Accounts API
  slug: saturnos-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-accounts-api-openapi.yml
- filename: saturnos-com-contacts-api-openapi.yml
  format: yaml
  label: Saturn Contacts API
  slug: saturnos-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-contacts-api-openapi.yml
- filename: saturnos-com-employees-api-openapi.yml
  format: yaml
  label: Saturn Employees API
  slug: saturnos-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-employees-api-openapi.yml
- filename: saturnos-com-meetingnotes-api-openapi.yml
  format: yaml
  label: Saturn Meeting Notes API
  slug: saturnos-com-meetingnotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-meetingnotes-api-openapi.yml
- filename: saturnos-com-webhooks-api-openapi.yml
  format: yaml
  label: Saturn Webhooks API
  slug: saturnos-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturnos-com/openapi/saturnos-com-webhooks-api-openapi.yml
consequence_counts:
  read: 11
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Saturn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Saturn exposes 31 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Saturn
provider_slug: saturnos-com
slug: saturnos-com-agentic-access
source_filename: saturnos-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/saturnos-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 11\n    acting: 20\n  by_consequence:\n    read: 11\n    write: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /partner/accounts\n  method: get\n  operationId: accounts_List accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/accounts\n  method: post\n  operationId: accounts_Create account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/accounts/{saturn_ref_id}\n  method: get\n  operationId: accounts_Get account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/accounts/{saturn_ref_id}\n  method: delete\n  operationId: accounts_Delete account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/accounts/{saturn_ref_id}\n  method: patch\n  operationId: accounts_Update account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/accounts/{saturn_ref_id}/contacts\n  method: post\n  operationId: accounts_Assign contacts to account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/accounts/{saturn_ref_id}/contacts/{contact_ref}\n  method: delete\n  operationId: accounts_Unassign contact from account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/contacts\n  method: get\n  operationId: contacts_List contacts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/contacts\n  method: post\n  operationId: contacts_Create contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/contacts/{saturn_ref_id}\n  method: get\n  operationId: contacts_Get contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/contacts/{saturn_ref_id}\n  method: delete\n  operationId: contacts_Delete contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/contacts/{saturn_ref_id}\n  method: patch\n  operationId: contacts_Update contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees\n  method: get\n  operationId: employees_List employees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/employees\n  method: post\n  operationId: employees_Create employee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}\n  method: get\n  operationId: employees_Get employee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/employees/{saturn_ref_id}\n  method: delete\n  operationId: employees_Delete employee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}\n  method: patch\n  operationId: employees_Update employee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/support-assignments\n  method: post\n  operationId: employees_Assign advisors (support)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/client-manager-assignments\n  method: get\n  operationId: employees_Get client manager assignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/employees/{saturn_ref_id}/client-manager-assignments\n  method: post\n  operationId: employees_Assign advisors (client manager)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/support-assignments/firm-wide\n  method: put\n  operationId: employees_Set firm-wide (support)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/support-assignments/firm-wide\n  method: delete\n  operationId: employees_Clear firm-wide (support)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /partner/employees/{saturn_ref_id}/support-assignments/{advisor_ref}\n  method: delete\n  operationId: employees_Unassign advisor (support)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/client-manager-assignments/firm-wide\n  method: put\n  operationId: employees_Set firm-wide (client manager)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/client-manager-assignments/firm-wide\n  method: delete\n  operationId: employees_Clear\
  \ firm-wide (client manager)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/employees/{saturn_ref_id}/client-manager-assignments/{advisor_ref}\n  method: delete\n  operationId: employees_Unassign advisor (client manager)\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/meeting_notes\n  method: get\n  operationId: meetingNotes_List meeting notes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/meeting_notes/{saturn_ref_id}\n\
  \  method: get\n  operationId: meetingNotes_Get meeting note\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/meeting_notes/{saturn_ref_id}/artifacts\n  method: get\n  operationId: meetingNotes_Get Meeting Artifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/meeting_notes/{saturn_ref_id}/fact_find\n  method: get\n  operationId: meetingNotes_Get fact find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/webhooks\n  method: post\n  operationId: webhooks_Register a webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/saturnos-com/agentic-access/saturnos-com-agentic-access.yml
summary_line: 31 operations · 20 acting
tags:
- Company
- Financial Advice
- Wealth Management
- Artificial Intelligence
- Meeting Notes
- Fintech
- CRM
- United Kingdom
---
