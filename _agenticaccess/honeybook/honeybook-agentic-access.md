---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 13
api_specs:
- filename: honeybook-projects-api-openapi.yml
  format: yaml
  label: HoneyBook Projects API
  slug: honeybook-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projects-api-openapi.yml
- filename: honeybook-contacts-api-openapi.yml
  format: yaml
  label: HoneyBook Contacts API
  slug: honeybook-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-contacts-api-openapi.yml
- filename: honeybook-pipeline-api-openapi.yml
  format: yaml
  label: HoneyBook Pipeline API
  slug: honeybook-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-pipeline-api-openapi.yml
- filename: honeybook-workspaces-api-openapi.yml
  format: yaml
  label: HoneyBook Workspaces API
  slug: honeybook-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-workspaces-api-openapi.yml
- filename: honeybook-companies-api-openapi.yml
  format: yaml
  label: HoneyBook Companies API
  slug: honeybook-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-companies-api-openapi.yml
- filename: honeybook-event-types-api-openapi.yml
  format: yaml
  label: HoneyBook Event types API
  slug: honeybook-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-event-types-api-openapi.yml
- filename: honeybook-inquiries-api-openapi.yml
  format: yaml
  label: HoneyBook Inquiries API
  slug: honeybook-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-inquiries-api-openapi.yml
- filename: honeybook-projecttypes-api-openapi.yml
  format: yaml
  label: HoneyBook Project Types API
  slug: honeybook-projecttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projecttypes-api-openapi.yml
- filename: honeybook-webhooks-api-openapi.yml
  format: yaml
  label: HoneyBook Webhooks API
  slug: honeybook-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-webhooks-api-openapi.yml
- filename: honeybook-custom-fields-api-openapi.yml
  format: yaml
  label: HoneyBook Custom Fields API
  slug: honeybook-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-custom-fields-api-openapi.yml
- filename: honeybook-lead-sources-api-openapi.yml
  format: yaml
  label: HoneyBook Lead Sources API
  slug: honeybook-lead-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-lead-sources-api-openapi.yml
consequence_counts:
  read: 13
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HoneyBook Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 39
overview: 'HoneyBook exposes 39 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 26 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HoneyBook
provider_slug: honeybook
slug: honeybook-agentic-access
source_filename: honeybook-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/honeybook-contacts-api-openapi.yml, openapi/honeybook-pipeline-api-openapi.yml,\n  openapi/honeybook-projects-api-openapi.yml, openapi/honeybook-workspaces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 26\n    connected: 13\n  by_consequence:\n    write: 26\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}\n  method: patch\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}\n  method: delete\n  operationId: deleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}/interaction\n  method: put\n  operationId: updateContactInteraction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}/tags/{tag_id}\n  method: put\n  operationId: addContactTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{id}/tags/{tag_id}\n  method: delete\n  operationId: removeContactTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contacts.write\n    - contacts.write_own\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pipeline\n  method: get\n  operationId: listPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipeline/counts\n  method: get\n  operationId: getPipelineCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects.read\n    - projects.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/payroll_employee_counts\n  method: get\n  operationId: getProjectPayrollEmployeeCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects.read\n    - projects.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/dates\n  method: post\n  operationId: createProjectDate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/dates/{date_id}\n  method: patch\n  operationId: updateProjectDate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/dates/{date_id}\n  method: delete\n  operationId: deleteProjectDate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/payroll_employees\n  method: get\n  operationId: listProjectPayrollEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects.read\n    - projects.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/payroll_employees/{employee_id}\n  method: put\n  operationId: addProjectPayrollEmployee\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/payroll_employees/{employee_id}\n  method: delete\n  operationId: removeProjectPayrollEmployee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/spaces/{space_id}\n  method: put\n  operationId: addProjectSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/spaces/{space_id}\n  method: delete\n  operationId: removeProjectSpace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/conflicts\n  method: get\n  operationId: getProjectConflicts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - projects.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/workspaces\n  method: post\n  operationId: createProjectWorkspace\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    - workspaces.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/counts\n  method: get\n  operationId: getWorkspaceCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/any\n  method: get\n  operationId: hasAnyWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - workspaces.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{id}\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    - workspaces.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{id}\n  method: patch\n  operationId: updateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}\n  method: delete\n  operationId: deleteWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/deletable\n  method: get\n  operationId: getWorkspaceDeletable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    - workspaces.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{id}/members\n  method: get\n  operationId: listWorkspaceMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - workspaces.read\n    - workspaces.read_own\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{id}/members/{user_id}\n  method: put\n  operationId: addWorkspaceMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/members/{user_id}\n  method: delete\n  operationId: removeWorkspaceMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/tags/{tag_id}\n  method: put\n  operationId: addWorkspaceTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/tags/{tag_id}\n  method: delete\n  operationId: removeWorkspaceTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/archive\n  method: post\n  operationId: archiveWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/unarchive\n  method: post\n  operationId: unarchiveWorkspace\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{id}/book\n  method: post\n  operationId: bookWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - workspaces.write\n    - workspaces.write_own\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/workspaces\n  method: post\n  operationId: createProjectWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - projects.write\n    - projects.write_own\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/honeybook/agentic-access/honeybook-agentic-access.yml
summary_line: 39 operations · 26 acting
tags:
- CRM
- Clientflow
- Proposals
- Contracts
- Invoicing
- Payments
- Scheduling
- Creative Entrepreneurs
- Small Business
---
