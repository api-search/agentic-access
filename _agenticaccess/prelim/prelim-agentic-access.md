---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: prelim-application-files-api-openapi.yml
  format: yaml
  label: Prelim Application Files API
  slug: prelim-application-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-application-files-api-openapi.yml
- filename: prelim-applications-api-openapi.yml
  format: yaml
  label: Prelim Applications API
  slug: prelim-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-applications-api-openapi.yml
- filename: prelim-forms-api-openapi.yml
  format: yaml
  label: Prelim Forms API
  slug: prelim-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-forms-api-openapi.yml
- filename: prelim-internal-users-api-openapi.yml
  format: yaml
  label: Prelim Internal Users API
  slug: prelim-internal-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-internal-users-api-openapi.yml
- filename: prelim-policies-api-openapi.yml
  format: yaml
  label: Prelim Policies API
  slug: prelim-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-policies-api-openapi.yml
- filename: prelim-roles-api-openapi.yml
  format: yaml
  label: Prelim Roles API
  slug: prelim-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim/openapi/prelim-roles-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prelim Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Prelim exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prelim
provider_slug: prelim
slug: prelim-agentic-access
source_filename: prelim-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/prelim-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /application-files/{application_file_id}/download\n  method: get\n  operationId: application-files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications\n  method: get\n  operationId: list-applications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /applications/{application_id}\n  method: get\n  operationId: application-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/application-files\n  method: get\n  operationId: list-application-files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms\n  method: get\n  operationId: list-forms-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{form_id}/download\n  method: get\n  operationId: retrieve-form\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal-users\n  method: get\n  operationId: list-internal-users\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal-users/{user-id}\n  method: post\n  operationId: create-internal-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal-users/{user-id}\n  method: delete\n  operationId: delete-internal-user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policies\n  method: get\n  operationId: list-policies\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roles\n  method: get\n  operationId: list-roles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prelim/agentic-access/prelim-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Banking
- Account Opening
- Customer Onboarding
- Financial Services
- Fintech
- Loan Origination
---
