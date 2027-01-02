---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 11
api_specs:
- filename: rotase-com-calendars-api-openapi.yml
  format: yaml
  label: Rotase Calendars API
  slug: rotase-com-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-calendars-api-openapi.yml
- filename: rotase-com-docs-api-openapi.yml
  format: yaml
  label: Rotase Docs API
  slug: rotase-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-docs-api-openapi.yml
- filename: rotase-com-employee-schedule-planner-api-openapi.yml
  format: yaml
  label: Rotase Employee Schedule Planner API
  slug: rotase-com-employee-schedule-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-employee-schedule-planner-api-openapi.yml
- filename: rotase-com-employees-api-openapi.yml
  format: yaml
  label: Rotase Employees API
  slug: rotase-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-employees-api-openapi.yml
- filename: rotase-com-examples-api-openapi.yml
  format: yaml
  label: Rotase Examples API
  slug: rotase-com-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-examples-api-openapi.yml
- filename: rotase-com-feedback-api-openapi.yml
  format: yaml
  label: Rotase Feedback API
  slug: rotase-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-feedback-api-openapi.yml
- filename: rotase-com-health-api-openapi.yml
  format: yaml
  label: Rotase Health API
  slug: rotase-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-health-api-openapi.yml
- filename: rotase-com-openapi-json-api-openapi.yml
  format: yaml
  label: Rotase Openapi.json API
  slug: rotase-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-openapi-json-api-openapi.yml
- filename: rotase-com-projects-api-openapi.yml
  format: yaml
  label: Rotase Projects API
  slug: rotase-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-projects-api-openapi.yml
- filename: rotase-com-schedules-api-openapi.yml
  format: yaml
  label: Rotase Schedules API
  slug: rotase-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-schedules-api-openapi.yml
- filename: rotase-com-stores-api-openapi.yml
  format: yaml
  label: Rotase Stores API
  slug: rotase-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotase-com/openapi/rotase-com-stores-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rotase Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/feedback
operation_count: 33
overview: 'Rotase exposes 33 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 21 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rotase
provider_slug: rotase-com
slug: rotase-com-agentic-access
source_filename: rotase-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rotase-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 22\n    connected: 11\n  by_consequence:\n    write: 21\n    read: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/projects/validate\n  method: post\n  operationId: projects_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/validate\n  method: post\n  operationId: stores_validate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/calendar\n  method: post\n  operationId: stores_calendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/working-days\n  method: post\n  operationId: stores_working_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/staffing-preview\n\
  \  method: post\n  operationId: stores_staffing_preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/monthly-demand\n  method: post\n  operationId: stores_monthly_demand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/opening-hours\n  method: post\n  operationId: stores_opening_hours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stores/staffing-requirements\n  method: post\n  operationId: stores_staffing_requirements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/employees/validate\n  method: post\n  operationId: employees_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/feasibility\n  method: post\n  operationId: schedules_feasibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/validate\n  method: post\n  operationId: schedules_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/conflicts\n  method: post\n  operationId: schedules_conflicts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/coverage\n  method: post\n  operationId: schedules_coverage\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/statistics\n  method: post\n  operationId: schedules_statistics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/generate\n  method: post\n  operationId: schedules_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/schedules/optimize\n  method: post\n  operationId: schedules_optimize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/assignments/validate\n  method: post\n  operationId: schedules_assignments_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/assignments/update\n  method: post\n  operationId: schedules_assignments_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/export/csv\n  method: post\n  operationId: projects_export_csv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples/store\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples/employees\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples/project\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/employees/monthly-targets\n  method: post\n  operationId: previewEmployeeMonthlyTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calendars/catalog\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/current-period\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/create\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/config\n  method: get\n  operationId: feedbackConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rotase-com/agentic-access/rotase-com-agentic-access.yml
summary_line: 33 operations · 22 acting
tags:
- Company
- Scheduling
- Employee Management
- Software-as-a-Service
---
