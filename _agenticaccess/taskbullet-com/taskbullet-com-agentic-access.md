---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: taskbullet-com-actions-api-openapi.yml
  format: yaml
  label: taskbullet-com Actions API
  slug: taskbullet-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-actions-api-openapi.yml
- filename: taskbullet-com-balance-api-openapi.yml
  format: yaml
  label: taskbullet-com Balance API
  slug: taskbullet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-balance-api-openapi.yml
- filename: taskbullet-com-delegate-api-openapi.yml
  format: yaml
  label: taskbullet-com Delegate API
  slug: taskbullet-com-delegate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-delegate-api-openapi.yml
- filename: taskbullet-com-tasks-api-openapi.yml
  format: yaml
  label: taskbullet-com Tasks API
  slug: taskbullet-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-tasks-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: taskbullet-com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'taskbullet-com exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: taskbullet-com
provider_slug: taskbullet-com
slug: taskbullet-com-agentic-access
source_filename: taskbullet-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/taskbullet-com-actions-api-openapi.yml, openapi/taskbullet-com-balance-api-openapi.yml,\n  openapi/taskbullet-com-delegate-api-openapi.yml, openapi/taskbullet-com-tasks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 5\n    connected: 6\n  by_consequence:\n    write: 5\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /actions\n  method: post\n  operationId: postActions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /actions\n  method: get\n  operationId: getActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/validate\n  method: post\n  operationId: postActionsValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/{actionId}\n  method: get\n  operationId: getActionsByActionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/{actionId}\n  method: patch\n  operationId: patchActionsByActionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /actions/{actionId}/approve\n  method: post\n  operationId: postActionsByActionIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/{actionId}/cancel\n  method: post\n  operationId: postActionsByActionIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /delegate\n  method: post\n  operationId: delegateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/taskbullet-com/agentic-access/taskbullet-com-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Company
- Virtual Assistant
- Software-as-a-Service
- US Business
- Productivity
---
