---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 8
api_specs:
- filename: kanban-attachments-api-openapi.yml
  format: yaml
  label: Kanban Tool Attachments API
  slug: kanban-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-attachments-api-openapi.yml
- filename: kanban-attachments-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Attachments.json API
  slug: kanban-attachments-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-attachments-json-api-openapi.yml
- filename: kanban-boards-api-openapi.yml
  format: yaml
  label: Kanban Tool Boards API
  slug: kanban-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-boards-api-openapi.yml
- filename: kanban-subtasks-api-openapi.yml
  format: yaml
  label: Kanban Tool Subtasks API
  slug: kanban-subtasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-subtasks-api-openapi.yml
- filename: kanban-subtasks-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Subtasks.json API
  slug: kanban-subtasks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-subtasks-json-api-openapi.yml
- filename: kanban-tasks-api-openapi.yml
  format: yaml
  label: Kanban Tool Tasks API
  slug: kanban-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-tasks-api-openapi.yml
- filename: kanban-tasks-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Tasks.json API
  slug: kanban-tasks-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-tasks-json-api-openapi.yml
- filename: kanban-time-trackers-api-openapi.yml
  format: yaml
  label: Kanban Tool Time Trackers API
  slug: kanban-time-trackers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-time-trackers-api-openapi.yml
- filename: kanban-time-trackers-json-api-openapi.yml
  format: yaml
  label: Kanban Tool Time Trackers.json API
  slug: kanban-time-trackers-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-time-trackers-json-api-openapi.yml
- filename: kanban-users-api-openapi.yml
  format: yaml
  label: Kanban Tool Users API
  slug: kanban-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanban/openapi/kanban-users-api-openapi.yml
consequence_counts:
  read: 8
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kanban Tool Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Kanban Tool exposes 22 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kanban Tool
provider_slug: kanban
slug: kanban-agentic-access
source_filename: kanban-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kanban-attachments-api-openapi.yml, openapi/kanban-attachments-json-api-openapi.yml,\n  openapi/kanban-boards-api-openapi.yml, openapi/kanban-subtasks-api-openapi.yml, openapi/kanban-subtasks-json-api-openapi.yml,\n  openapi/kanban-tasks-api-openapi.yml, openapi/kanban-tasks-json-api-openapi.yml, openapi/kanban-time-trackers-api-openapi.yml,\n  openapi/kanban-time-trackers-json-api-openapi.yml, openapi/kanban-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 14\n    connected: 8\n  by_consequence:\n    write: 14\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /attachments/{attachment_id}/detach.json\n  method:\
  \ delete\n  operationId: detachAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attachments/{attachment_id}/set_mode.json\n  method: patch\n  operationId: setAttachmentMode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attachments.json\n  method: post\n  operationId: createAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /boards/{board_id}/preload.json\n  method: get\n  operationId: getBoardPreload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boards/{board_id}.json\n  method: get\n  operationId: getBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /boards/{board_id}/changelog.json\n  method: get\n  operationId: getBoardChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subtasks/{subtask_id}.json\n  method: patch\n  operationId: updateSubtask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subtasks/{subtask_id}.json\n  method: delete\n  operationId: deleteSubtask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subtasks/reorder.json\n  method: put\n  operationId: reorderSubtasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subtasks.json\n  method: post\n  operationId: createSubtask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/search.json\n  method: get\n  operationId: searchTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/preload.json\n  method: get\n  operationId: getTaskPreload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}.json\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}.json\n  method: patch\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/comments.json\n  method: post\n  operationId: createComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/comments/{comment_id}.json\n  method: delete\n  operationId: deleteComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks.json\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time_trackers/{time_tracker_id}.json\n  method: put\n  operationId: updateTimeTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time_trackers/{time_tracker_id}.json\n  method: delete\n  operationId: deleteTimeTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time_trackers.json\n\
  \  method: post\n  operationId: createTimeTracker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{user_id}.json\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/current.json\n  method: get\n  operationId: getCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kanban/agentic-access/kanban-agentic-access.yml
summary_line: 22 operations · 14 acting
tags:
- Agile
- Boards
- Kanban
- Project Management
- Task Management
- Time Tracking
- Workflows
---
