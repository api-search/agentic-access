---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 20
api_specs:
- filename: lawvu-contracts-api-openapi.yml
  format: yaml
  label: LawVu Contracts API
  slug: lawvu-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-contracts-api-openapi.yml
- filename: lawvu-fields-api-openapi.yml
  format: yaml
  label: LawVu Fields API
  slug: lawvu-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-fields-api-openapi.yml
- filename: lawvu-files-api-openapi.yml
  format: yaml
  label: LawVu Files API
  slug: lawvu-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-files-api-openapi.yml
- filename: lawvu-invoices-api-openapi.yml
  format: yaml
  label: LawVu Invoices API
  slug: lawvu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-invoices-api-openapi.yml
- filename: lawvu-matters-api-openapi.yml
  format: yaml
  label: LawVu Matters API
  slug: lawvu-matters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-matters-api-openapi.yml
- filename: lawvu-teams-api-openapi.yml
  format: yaml
  label: LawVu Teams API
  slug: lawvu-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-teams-api-openapi.yml
- filename: lawvu-users-api-openapi.yml
  format: yaml
  label: LawVu Users API
  slug: lawvu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawvu/openapi/lawvu-users-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LawVu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/invoices/{invoiceId}
operation_count: 32
overview: 'LawVu exposes 32 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LawVu
provider_slug: lawvu
slug: lawvu-agentic-access
source_filename: lawvu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lawvu-contracts-api-openapi.yml, openapi/lawvu-fields-api-openapi.yml, openapi/lawvu-files-api-openapi.yml,\n  openapi/lawvu-invoices-api-openapi.yml, openapi/lawvu-matters-api-openapi.yml, openapi/lawvu-teams-api-openapi.yml,\n  openapi/lawvu-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 20\n    acting: 12\n  by_consequence:\n    read: 20\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/contracts\n  method: get\n  operationId: get-v2-contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/contracts\n  method: post\n  operationId: post-v2-contracts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contracts/{contractId}\n  method: get\n  operationId: get-v2-contracts-contractid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contracts/{contractId}\n  method: patch\n  operationId: patch-v2-contracts-contractid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contracts/{contractId}/files/{fileId}\n\
  \  method: get\n  operationId: get-v2-contracts-contractid-files-fileid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contractTypes\n  method: get\n  operationId: get-v2-contracttypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/fields\n  method: get\n  operationId: get-v2-fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/fields/{fieldId}/options\n  method: get\n  operationId: get-v2-fields-fieldid-options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/fields/{fieldId}/options\n  method: post\n  operationId: post-v2-fields-fieldid-options\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/fields/{fieldId}/options/{value}\n  method: get\n  operationId: get-v2-fields-fieldid-options-value\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/fields/{fieldId}/options/{value}\n  method: patch\n  operationId: patch-v2-fields-fieldid-options-value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/fields/{fieldId}/options/{value}\n  method: delete\n  operationId:\
  \ delete-v2-fields-fieldid-options-value\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files\n  method: get\n  operationId: get-v2-files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/files\n  method: post\n  operationId: post-v2-files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files/{fileId}\n  method: get\n  operationId: get-v2-files-fileid\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/files/{fileId}\n  method: delete\n  operationId: delete-v2-files-fileid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files/{fileId}\n  method: patch\n  operationId: patch-v2-files-fileid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files/{fileId}\n  method: post\n  operationId: post-v2-files-fileid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files/{fileId}/content\n  method: get\n  operationId: get-v2-files-fileid-content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n  operationId: get-v1-invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{invoiceId}\n  method: patch\n  operationId: patch-v1-invoices-invoiceid\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices/recipients\n  method: get\n  operationId: get-v1-invoices-recipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/matters\n  method: get\n  operationId: get-v2-matters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/matters\n  method: post\n  operationId: post-v2-matters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/matters/{matterId}\n  method: get\n  operationId: get-v2-matters-matterid\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/matters/{matterId}\n  method: patch\n  operationId: patch-v2-matters-matterid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/matters/{matterId}/files/{fileId}\n  method: get\n  operationId: get-v2-matters-matterid-files-fileid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/matterTypes\n  method: get\n  operationId: get-v2-mattertypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/teams\n  method: get\n  operationId: get-v2-teams\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/teams/{teamId}\n  method: get\n  operationId: get-v2-teams-teamid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users\n  method: get\n  operationId: get-v2-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}\n  method: get\n  operationId: get-v2-users-userid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lawvu/agentic-access/lawvu-agentic-access.yml
summary_line: 32 operations · 12 acting
tags:
- Company
- Legal
- Legal Tech
- Legal Operations
- Contract Lifecycle Management
- Matter Management
- Document Management
- Spend Management
- Software-as-a-Service
- Workflows
---
