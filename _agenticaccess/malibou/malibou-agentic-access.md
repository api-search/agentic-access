---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: malibou-absences-api-openapi.yml
  format: yaml
  label: malibou Absences API
  slug: malibou-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-absences-api-openapi.yml
- filename: malibou-collaborators-api-openapi.yml
  format: yaml
  label: malibou Collaborators API
  slug: malibou-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-collaborators-api-openapi.yml
- filename: malibou-contracts-api-openapi.yml
  format: yaml
  label: malibou Contracts API
  slug: malibou-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-contracts-api-openapi.yml
- filename: malibou-reports-api-openapi.yml
  format: yaml
  label: malibou Reports API
  slug: malibou-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-reports-api-openapi.yml
- filename: malibou-work-locations-api-openapi.yml
  format: yaml
  label: malibou Work Locations API
  slug: malibou-work-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/malibou/openapi/malibou-work-locations-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: malibou Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'malibou exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: malibou
provider_slug: malibou
slug: malibou-agentic-access
source_filename: malibou-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/malibou-public-api.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /organizations/{organizationId}/collaborators\n  method: get\n  operationId: getCollaborators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/collaborators\n  method: post\n  operationId: createCollaborator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/absences\n  method: get\n  operationId: getAbsences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/absences\n  method: post\n  operationId: createAbsence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/absences/{absenceId}/delete\n  method: post\n  operationId: deleteAbsence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/work-locations\n  method: get\n  operationId: getWorkLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/work-locations\n  method: post\n  operationId: createWorkLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/contracts\n  method: get\n  operationId: getContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/contracts/{contractId}\n  method: get\n  operationId: getContractById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/reports\n  method: get\n  operationId: getReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/reports/{reportId}/data\n  method: get\n  operationId: getReportData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/collaborators/{collaboratorId}\n  method: get\n  operationId: getCollaboratorById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/malibou/agentic-access/malibou-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Human Resources
- Payroll
- Software-as-a-Service
- French
- Company
---
