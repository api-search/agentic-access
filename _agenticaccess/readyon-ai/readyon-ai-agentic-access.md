---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 14
api_specs:
- filename: readyon-ai-attributes-api-openapi.yml
  format: yaml
  label: ReadyOn Attributes API
  slug: readyon-ai-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-attributes-api-openapi.yml
- filename: readyon-ai-authentication-api-openapi.yml
  format: yaml
  label: ReadyOn Authentication API
  slug: readyon-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-authentication-api-openapi.yml
- filename: readyon-ai-automated-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Automated Scheduling API
  slug: readyon-ai-automated-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-automated-scheduling-api-openapi.yml
- filename: readyon-ai-hierarchies-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchies API
  slug: readyon-ai-hierarchies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchies-api-openapi.yml
- filename: readyon-ai-hierarchy-management-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchy Management API
  slug: readyon-ai-hierarchy-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchy-management-api-openapi.yml
- filename: readyon-ai-notifications-api-openapi.yml
  format: yaml
  label: ReadyOn Notifications API
  slug: readyon-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-notifications-api-openapi.yml
- filename: readyon-ai-reporting-api-openapi.yml
  format: yaml
  label: ReadyOn Reporting API
  slug: readyon-ai-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-reporting-api-openapi.yml
- filename: readyon-ai-robo-fill-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Robo-Fill Scheduling API
  slug: readyon-ai-robo-fill-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-robo-fill-scheduling-api-openapi.yml
- filename: readyon-ai-schedules-api-openapi.yml
  format: yaml
  label: ReadyOn Schedules API
  slug: readyon-ai-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-schedules-api-openapi.yml
- filename: readyon-ai-shift-management-api-openapi.yml
  format: yaml
  label: ReadyOn Shift Management API
  slug: readyon-ai-shift-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-shift-management-api-openapi.yml
- filename: readyon-ai-workers-api-openapi.yml
  format: yaml
  label: ReadyOn Workers API
  slug: readyon-ai-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-workers-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReadyOn Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /notifications/send
operation_count: 50
overview: 'ReadyOn exposes 50 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 35 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReadyOn
provider_slug: readyon-ai
slug: readyon-ai-agentic-access
source_filename: readyon-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/readyon-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    acting: 36\n    connected: 14\n  by_consequence:\n    write: 35\n    read: 14\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/verify-jwt-token\n  method: post\n  operationId: verifyJWTToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/token\n  method: post\n  operationId: oauth20Token\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/create\n  method: post\n  operationId: createWorker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers\n  method: get\n  operationId: retrieveAllWorkers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workers/{workerId}\n  method: get\n  operationId: retrieveWorkerByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /workers/{workerId}/update\n  method: put\n  operationId: updateWorker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/{workerId}/remove\n  method: delete\n  operationId: deleteWorker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/{workerId}/attributes\n  method: post\n  operationId: linkAttributeToWorker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/{worker_id}/seniority/update\n  method: put\n  operationId: updateSeniorityForDepartmentRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/{worker_id}/seniority\n  method: get\n  operationId: retrieveSeniorityDetailsForWorker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workers/bulk\n  method: post\n  operationId: bulkCreateWorkers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workers/{workerId}/report\n  method: get\n  operationId: generateWorkerReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules\n  method: get\n  operationId: retrieveAllSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}\n  method: put\n  operationId: updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/create\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/shifts/{shift_id}\n  method: get\n  operationId: retrieveShiftDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}/shifts/{shift_id}/assign-workers\n  method: post\n  operationId: assignWorkersToShift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/shifts/{shift_id}/requests\n  method: post\n  operationId: createShiftRequest\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/auto-schedule\n  method: post\n  operationId: autoScheduleShifts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attributes/create\n  method: post\n  operationId: createAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /attributes\n  method: get\n  operationId: retrieveAllAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attributes/link\n  method: post\n  operationId: linkAttributeToEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attributes/{attribute_id}\n  method: delete\n  operationId: deleteAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/companies\n  method: post\n  operationId: createCompany\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/locations\n  method: post\n  operationId: createLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/departments\n  method: post\n  operationId: createDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /hierarchies/roles\n  method: post\n  operationId: createRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/work-schedule-types/create\n  method: post\n  operationId: createWorkScheduleType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/work-schedule-types\n  method: get\n  operationId: retrieveWorkScheduleTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/attendance/worker\n\
  \  method: get\n  operationId: generateWorkerAttendanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/performance/shift\n  method: get\n  operationId: generateShiftPerformanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/department\n  method: get\n  operationId: generateDepartmentalReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/send\n  method: post\n  operationId: sendNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/automated/create\n  method: post\n  operationId: configureAutomatedNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/automated\n  method: get\n  operationId: retrieveAutomatedNotificationRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}/resolve-conflicts\n  method: post\n  operationId: resolveShiftConflicts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/shifts/bulk\n  method: post\n  operationId: bulkShiftCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/versions\n  method: post\n  operationId: createScheduleVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/auto-schedule\n  method: post\n  operationId: autoScheduleShiftsSchedules\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/predict-reliability\n  method: get\n  operationId: predictRosterReliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}/fill-unassigned-shifts\n  method: post\n  operationId: fillUnassignedShifts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/shifts/{shift_id}/robo-fill\n  method: post\n  operationId: initiateRoboFillForShifts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules/{schedule_id}/shifts/{shift_id}/robo-fill/status\n  method: get\n  operationId: retrieveRoboFillProcessStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}/shifts/{shift_id}/robo-fill/cancel\n  method: post\n  operationId: cancelRoboFillProcess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/nodes/{node_id}/move\n  method: post\n  operationId:\
  \ moveHierarchyNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/nodes/{node_id}/attributes\n  method: post\n  operationId: addCustomAttributesToHierarchyNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hierarchies/nodes/bulk\n  method: post\n  operationId: bulkCreateHierarchyNodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /shifts\n  method: post\n  operationId: createShift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shift-patterns\n  method: post\n  operationId: createShiftPattern\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shifts/{shift_id}\n  method: put\n  operationId: updateShift\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/readyon-ai/agentic-access/readyon-ai-agentic-access.yml
summary_line: 50 operations · 36 acting
tags:
- Company
- Workforce Management
- Scheduling
- Frontline Workforce
- Human Resources
- Labor Optimization
- Artificial Intelligence
- Shift Management
---
