---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: planzer-io-account-api-openapi.yml
  format: yaml
  label: Planzer.io Account API
  slug: planzer-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-account-api-openapi.yml
- filename: planzer-io-projects-and-tags-api-openapi.yml
  format: yaml
  label: Planzer.io Projects and tags API
  slug: planzer-io-projects-and-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-projects-and-tags-api-openapi.yml
- filename: planzer-io-tasks-api-openapi.yml
  format: yaml
  label: Planzer.io Tasks API
  slug: planzer-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-tasks-api-openapi.yml
- filename: planzer-io-webhooks-api-openapi.yml
  format: yaml
  label: Planzer.io Webhooks API
  slug: planzer-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planzer-io/openapi/planzer-io-webhooks-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Planzer.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Planzer.io exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Planzer.io
provider_slug: planzer-io
slug: planzer-io-agentic-access
source_filename: planzer-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/planzer-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{taskId}/complete\n  method: post\n  operationId: completeTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/planzer-io/agentic-access/planzer-io-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Productivity
- Planner
- Calendar
- Time Blocking
---
