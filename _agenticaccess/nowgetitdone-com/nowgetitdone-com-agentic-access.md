---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 20
api_specs:
- filename: nowgetitdone-com-api-keys-api-openapi.yml
  format: yaml
  label: GetItDone API keys API
  slug: nowgetitdone-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-api-keys-api-openapi.yml
- filename: nowgetitdone-com-attachments-api-openapi.yml
  format: yaml
  label: GetItDone Attachments API
  slug: nowgetitdone-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-attachments-api-openapi.yml
- filename: nowgetitdone-com-daily-plan-api-openapi.yml
  format: yaml
  label: GetItDone Daily plan API
  slug: nowgetitdone-com-daily-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-daily-plan-api-openapi.yml
- filename: nowgetitdone-com-members-api-openapi.yml
  format: yaml
  label: GetItDone Members API
  slug: nowgetitdone-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-members-api-openapi.yml
- filename: nowgetitdone-com-notes-api-openapi.yml
  format: yaml
  label: GetItDone Notes API
  slug: nowgetitdone-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-notes-api-openapi.yml
- filename: nowgetitdone-com-organizations-api-openapi.yml
  format: yaml
  label: GetItDone Organizations API
  slug: nowgetitdone-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-organizations-api-openapi.yml
- filename: nowgetitdone-com-projects-api-openapi.yml
  format: yaml
  label: GetItDone Projects API
  slug: nowgetitdone-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-projects-api-openapi.yml
- filename: nowgetitdone-com-task-dependencies-api-openapi.yml
  format: yaml
  label: GetItDone Task dependencies API
  slug: nowgetitdone-com-task-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-task-dependencies-api-openapi.yml
- filename: nowgetitdone-com-task-occurrences-api-openapi.yml
  format: yaml
  label: GetItDone Task occurrences API
  slug: nowgetitdone-com-task-occurrences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-task-occurrences-api-openapi.yml
- filename: nowgetitdone-com-tasks-api-openapi.yml
  format: yaml
  label: GetItDone Tasks API
  slug: nowgetitdone-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-tasks-api-openapi.yml
- filename: nowgetitdone-com-usage-api-openapi.yml
  format: yaml
  label: GetItDone Usage API
  slug: nowgetitdone-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-usage-api-openapi.yml
- filename: nowgetitdone-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: GetItDone Webhook endpoints API
  slug: nowgetitdone-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowgetitdone-com/openapi/nowgetitdone-com-webhook-endpoints-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  safety-critical: 1
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: GetItDone Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook-endpoints/{endpoint_id}/test-event
operation_count: 48
overview: 'GetItDone exposes 48 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 26 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetItDone
provider_slug: nowgetitdone-com
slug: nowgetitdone-com-agentic-access
source_filename: nowgetitdone-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nowgetitdone-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 20\n    acting: 28\n  by_consequence:\n    read: 20\n    write: 26\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}\n  method: patch\n  operationId: updateTask\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/archive\n  method: post\n  operationId: archiveTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/unarchive\n  method: post\n  operationId: unarchiveTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/tasks/{task_id}/history\n  method: get\n  operationId: listTaskHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/occurrences\n  method: get\n  operationId: listTaskOccurrences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/occurrences/{occurrence_date}\n  method: patch\n  operationId: setTaskOccurrenceStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/dependencies\n  method: get\n  operationId: listTaskDependencies\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/dependencies\n  method: post\n  operationId: addTaskDependency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/dependencies/{blocker_task_id}\n  method: delete\n  operationId: removeTaskDependency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/daily-plan\n  method: get\n  operationId: getDailyPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/daily-plan\n  method: patch\n  operationId: setDailyPlanStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/daily-plan/entries\n  method: post\n  operationId: createDailyPlanEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/daily-plan/entries/{entry_id}\n  method: patch\n  operationId: moveDailyPlanEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/daily-plan/entries/{entry_id}\n  method: delete\n  operationId: deleteDailyPlanEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/attachments\n  method: get\n  operationId: listTaskAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/attachments\n  method: post\n  operationId: createTaskAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/attachments/uploads\n  method: post\n  operationId: createAttachmentUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{attachment_id}/download-url\n  method: get\n  operationId: getAttachmentDownloadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notes\n  method: get\n  operationId: listNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/notes\n  method: post\n  operationId: createNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notes/{note_id}\n  method: get\n  operationId: getNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notes/{note_id}\n  method: patch\n  operationId: updateNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notes/{note_id}/append\n  method: post\n  operationId: appendNote\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task_id}/notes\n  method: post\n  operationId: appendTaskNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}\n  method: get\n  operationId: getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints/{endpoint_id}\n  method: patch\n  operationId: updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}/rotate-secret\n  method: post\n  operationId: rotateWebhookEndpointSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}/verify\n  method: post\n  operationId: verifyWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}/test-event\n\
  \  method: post\n  operationId: testWebhookEndpointEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}/deliveries\n  method: get\n  operationId: listWebhookEndpointDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints/{endpoint_id}/deliveries/{delivery_id}/replay\n  method: post\n  operationId: replayWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{endpoint_id}/replay-failed\n  method: post\n  operationId: replayFailedWebhookDeliveries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nowgetitdone-com/agentic-access/nowgetitdone-com-agentic-access.yml
summary_line: 48 operations · 28 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Task Management
- Collaboration
- Productivity
- Software-as-a-Service
---
