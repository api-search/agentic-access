---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 14
api_specs:
- filename: loopgantt-com-gantt-api-openapi.yml
  format: yaml
  label: LoopGantt Gantt API
  slug: loopgantt-com-gantt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-gantt-api-openapi.yml
- filename: loopgantt-com-links-api-openapi.yml
  format: yaml
  label: LoopGantt Links API
  slug: loopgantt-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-links-api-openapi.yml
- filename: loopgantt-com-me-api-openapi.yml
  format: yaml
  label: LoopGantt Me API
  slug: loopgantt-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-me-api-openapi.yml
- filename: loopgantt-com-meetings-api-openapi.yml
  format: yaml
  label: LoopGantt Meetings API
  slug: loopgantt-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-meetings-api-openapi.yml
- filename: loopgantt-com-projects-api-openapi.yml
  format: yaml
  label: LoopGantt Projects API
  slug: loopgantt-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-projects-api-openapi.yml
- filename: loopgantt-com-schedule-api-openapi.yml
  format: yaml
  label: LoopGantt Schedule API
  slug: loopgantt-com-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-schedule-api-openapi.yml
- filename: loopgantt-com-tasks-api-openapi.yml
  format: yaml
  label: LoopGantt Tasks API
  slug: loopgantt-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-tasks-api-openapi.yml
- filename: loopgantt-com-templates-api-openapi.yml
  format: yaml
  label: LoopGantt Templates API
  slug: loopgantt-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopgantt-com/openapi/loopgantt-com-templates-api-openapi.yml
consequence_counts:
  read: 14
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LoopGantt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'LoopGantt exposes 26 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LoopGantt
provider_slug: loopgantt-com
slug: loopgantt-com-agentic-access
source_filename: loopgantt-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/loopgantt-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 12\n    connected: 14\n  by_consequence:\n    write: 12\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gantt\n  method: post\n  operationId: createGantt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gantt/{token}\n  method: get\n  operationId: getGanttByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedule\n  method: post\n  operationId: scheduleProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n\
  \  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{slug}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gantt/{token}/image.png\n  method: get\n  operationId: getGanttImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}\n  method: patch\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}\n  method: delete\n  operationId: deleteTask\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}/comments\n  method: get\n  operationId: listTaskComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/comments\n  method: post\n  operationId: addTaskComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}/links\n  method: get\n  operationId: listTaskLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/links\n  method: post\n  operationId: addTaskLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}/attachments\n  method: get\n  operationId: listTaskAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/attachments\n  method: post\n  operationId: uploadTaskAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /tasks/{taskId}/attachments/{attachmentId}\n  method: get\n  operationId: getTaskAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/attachments/{attachmentId}\n  method: delete\n  operationId: deleteTaskAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}/attachments/{attachmentId}/complete\n  method: post\n  operationId: completeTaskAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /links\n  method: get\n  operationId: findTasksByLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings\n  method: get\n  operationId: listMeetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings\n  method: post\n  operationId: createMeeting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/loopgantt-com/agentic-access/loopgantt-com-agentic-access.yml
summary_line: 26 operations · 12 acting
tags:
- Project Management
- Artificial Intelligence
- Gantt Chart
- Scheduling
- Software-as-a-Service
---
