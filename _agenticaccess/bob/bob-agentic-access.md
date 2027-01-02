---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 13
api_specs:
- filename: bob-attendance-api-openapi.yml
  format: yaml
  label: HiBob Attendance API
  slug: bob-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-attendance-api-openapi.yml
- filename: bob-documents-api-openapi.yml
  format: yaml
  label: HiBob Documents API
  slug: bob-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-documents-api-openapi.yml
- filename: bob-employee-tables-api-openapi.yml
  format: yaml
  label: HiBob Employee Tables API
  slug: bob-employee-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-employee-tables-api-openapi.yml
- filename: bob-goals-api-openapi.yml
  format: yaml
  label: HiBob Goals API
  slug: bob-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-goals-api-openapi.yml
- filename: bob-hiring-api-openapi.yml
  format: yaml
  label: HiBob Hiring API
  slug: bob-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-hiring-api-openapi.yml
- filename: bob-learning-api-openapi.yml
  format: yaml
  label: HiBob Learning API
  slug: bob-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-learning-api-openapi.yml
- filename: bob-people-api-openapi.yml
  format: yaml
  label: HiBob People API
  slug: bob-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-people-api-openapi.yml
- filename: bob-projects-api-openapi.yml
  format: yaml
  label: HiBob Projects API
  slug: bob-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bob/openapi/bob-projects-api-openapi.yml
consequence_counts:
  read: 13
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HiBob Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'HiBob exposes 28 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HiBob
provider_slug: bob
slug: bob-agentic-access
source_filename: bob-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/bob-attendance-api-openapi.yml, openapi/bob-documents-api-openapi.yml, openapi/bob-employee-tables-api-openapi.yml,\n  openapi/bob-goals-api-openapi.yml, openapi/bob-hiring-api-openapi.yml, openapi/bob-learning-api-openapi.yml,\n  openapi/bob-people-api-openapi.yml, openapi/bob-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 13\n    acting: 15\n  by_consequence:\n    read: 13\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /attendance/entries/search\n  method: post\n  operationId: postAttendanceEntriesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /attendance/entries\n  method: post\n  operationId: postAttendanceEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attendance/employees/{employeeId}/entries\n  method: patch\n  operationId: patchAttendanceEmployeesByEmployeeIdEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attendance-entries/{entryId}\n  method: post\n  operationId: postAttendanceEntriesByEntryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/people/{id}/confidential\n  method: post\n  operationId: postDocsPeopleByIdConfidential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/people/{id}/confidential/{docid}\n  method: delete\n  operationId: deleteDocsPeopleByIdConfidentialByDocid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/people/{id}\n\
  \  method: get\n  operationId: getDocsPeopleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}/employment\n  method: get\n  operationId: getPeopleByIdEmployment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}/salaries\n  method: get\n  operationId: getPeopleByIdSalaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}/work\n  method: get\n  operationId: getPeopleByIdWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/{id}/bank-accounts\n  method: post\n  operationId: postPeopleByIdBankAccounts\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /goals/goals/search\n  method: post\n  operationId: postGoalsGoalsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /goals/goals\n  method: post\n  operationId: postGoalsGoals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /goals/goals/{goalId}\n  method: patch\n  operationId: patchGoalsGoalsByGoalId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hiring/applications/search\n  method: post\n  operationId: postHiringApplicationsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hiring/candidates/search\n  method: post\n  operationId: postHiringCandidatesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hiring/job-openings/search\n  method: post\n  operationId: postHiringJobOpeningsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hiring/job-ads/search\n  method: post\n  operationId: postHiringJobAdsSearch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learning/lms-integrations\n  method: post\n  operationId: postLearningLmsIntegrations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /learning/lms-integrations/{provider-identifier}/training-content\n  method: post\n  operationId: postLearningLmsIntegrationsByProviderIdentifierTrainingContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/search\n  method:\
  \ post\n  operationId: postPeopleSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: post\n  operationId: postPeople\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{identifier}\n  method: put\n  operationId: putPeopleByIdentifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{identifier}\n  method: post\n  operationId: postPeopleByIdentifier\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles\n  method: get\n  operationId: getProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attendance/projects/search\n  method: post\n  operationId: postAttendanceProjectsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attendance/projects\n  method: post\n  operationId: postAttendanceProjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /attendance/project-tasks\n  method: post\n  operationId: postAttendanceProjectTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bob/agentic-access/bob-agentic-access.yml
summary_line: 28 operations · 15 acting
tags:
- Human Resources
- HRIS
- Employee Management
- Time Off
- Attendance
- Payroll
- Workforce Planning
- Onboarding
- Goals
- OKRs
---
