---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: mycase-case-stages-api-openapi.yml
  format: yaml
  label: MyCase Case Stages API
  slug: mycase-case-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-case-stages-api-openapi.yml
- filename: mycase-cases-api-openapi.yml
  format: yaml
  label: MyCase Cases API
  slug: mycase-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-cases-api-openapi.yml
- filename: mycase-companies-api-openapi.yml
  format: yaml
  label: MyCase Companies API
  slug: mycase-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-companies-api-openapi.yml
- filename: mycase-contacts-api-openapi.yml
  format: yaml
  label: MyCase Contacts API
  slug: mycase-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-contacts-api-openapi.yml
- filename: mycase-documents-api-openapi.yml
  format: yaml
  label: MyCase Documents API
  slug: mycase-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-documents-api-openapi.yml
- filename: mycase-events-api-openapi.yml
  format: yaml
  label: MyCase Events API
  slug: mycase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-events-api-openapi.yml
- filename: mycase-firm-api-openapi.yml
  format: yaml
  label: MyCase Firm API
  slug: mycase-firm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mycase/openapi/mycase-firm-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyCase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'MyCase exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyCase
provider_slug: mycase
slug: mycase-agentic-access
source_filename: mycase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/mycase-case-stages-api-openapi.yml, openapi/mycase-cases-api-openapi.yml, openapi/mycase-companies-api-openapi.yml,\n  openapi/mycase-contacts-api-openapi.yml, openapi/mycase-documents-api-openapi.yml, openapi/mycase-events-api-openapi.yml,\n  openapi/mycase-firm-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /case_stages\n  method: get\n  operationId: getCaseStages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /clients/{clientId}/cases\n  method: get\n  operationId: getCasesForClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: getCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cases/{caseId}/client_relationships\n  method: post\n  operationId: createClientRelationshipForCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/documents\n  method: post\n  operationId: createDocumentForCase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cases/{caseId}/documents_folder\n  method: get\n  operationId: getCaseDocumentsFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{eventId}\n  method: patch\n  operationId: updateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firm\n  method: get\n  operationId: getFirm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mycase/agentic-access/mycase-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Billing
- Calendaring
- Case Management
- Client Portal
- Document Management
- Invoicing
- Law Firms
- Legal
- Legal Practice Management
- Legal Tech
- Matter Management
- OAuth
- Payments
- Practice Management
- Time Tracking
- Webhook
- Authentication
---
