---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: personio-absence-periods-api-openapi.yml
  format: yaml
  label: Personio Absence Periods API
  slug: personio-absence-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absence-periods-api-openapi.yml
- filename: personio-auth-api-openapi.yml
  format: yaml
  label: Personio Auth API
  slug: personio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-auth-api-openapi.yml
- filename: personio-persons-api-openapi.yml
  format: yaml
  label: Personio Persons API
  slug: personio-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-persons-api-openapi.yml
- filename: personio-projects-api-openapi.yml
  format: yaml
  label: Personio Projects API
  slug: personio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-projects-api-openapi.yml
- filename: personio-webhooks-api-openapi.yml
  format: yaml
  label: Personio Webhooks API
  slug: personio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-webhooks-api-openapi.yml
- filename: personio-absences-api-openapi.yml
  format: yaml
  label: Personio Absences API
  slug: personio-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absences-api-openapi.yml
- filename: personio-application-api-openapi.yml
  format: yaml
  label: Personio Application API
  slug: personio-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-api-openapi.yml
- filename: personio-application-documents-api-openapi.yml
  format: yaml
  label: Personio Application Documents API
  slug: personio-application-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-documents-api-openapi.yml
- filename: personio-attendances-api-openapi.yml
  format: yaml
  label: Personio Attendances API
  slug: personio-attendances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-attendances-api-openapi.yml
- filename: personio-custom-reports-api-openapi.yml
  format: yaml
  label: Personio Custom Reports API
  slug: personio-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-custom-reports-api-openapi.yml
- filename: personio-deprecated-applicant-api-openapi.yml
  format: yaml
  label: Personio [DEPRECATED] Applicant API
  slug: personio-deprecated-applicant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-deprecated-applicant-api-openapi.yml
- filename: personio-documents-api-openapi.yml
  format: yaml
  label: Personio Documents API
  slug: personio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-documents-api-openapi.yml
- filename: personio-employees-api-openapi.yml
  format: yaml
  label: Personio Employees API
  slug: personio-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-employees-api-openapi.yml
- filename: personio-xml-api-openapi.yml
  format: yaml
  label: Personio XML API
  slug: personio-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-xml-api-openapi.yml
consequence_counts:
  read: 3
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Personio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Personio exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Personio
provider_slug: personio
slug: personio-agentic-access
source_filename: personio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/personio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 6\n    connected: 3\n  by_consequence:\n    write: 6\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/token\n  method: post\n  operationId: createAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /persons\n  method: get\n  operationId: listPersons\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /persons\n  method: post\n  operationId: createPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /persons/{person_id}\n  method: patch\n  operationId: patchPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /absence-periods\n  method: get\n  operationId: listAbsencePeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /absence-periods\n  method: post\n  operationId: createAbsencePeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/personio/agentic-access/personio-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Human Resources
- HRIS
- Recruiting
- Applicant Tracking
- Absence Management
- Time Tracking
- Europe HR
---
