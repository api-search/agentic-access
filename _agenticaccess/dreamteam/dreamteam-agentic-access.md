---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: dreamteam-find-records-api-openapi.yml
  format: yaml
  label: Dreamteam Find Records API
  slug: dreamteam-find-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-find-records-api-openapi.yml
- filename: dreamteam-pipelines-api-openapi.yml
  format: yaml
  label: Dreamteam Pipelines API
  slug: dreamteam-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-pipelines-api-openapi.yml
- filename: dreamteam-records-api-openapi.yml
  format: yaml
  label: Dreamteam Records API
  slug: dreamteam-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-records-api-openapi.yml
- filename: dreamteam-schema-api-openapi.yml
  format: yaml
  label: Dreamteam Schema API
  slug: dreamteam-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-schema-api-openapi.yml
- filename: dreamteam-tasks-api-openapi.yml
  format: yaml
  label: Dreamteam Tasks API
  slug: dreamteam-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-tasks-api-openapi.yml
- filename: dreamteam-users-api-openapi.yml
  format: yaml
  label: Dreamteam Users API
  slug: dreamteam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-users-api-openapi.yml
consequence_counts:
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dreamteam Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Dreamteam exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dreamteam
provider_slug: dreamteam
slug: dreamteam-agentic-access
source_filename: dreamteam-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/dreamteam-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/objects\n  method: get\n  operationId: list-object-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/objects/{object}\n  method: get\n  operationId: describe-object\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/objects/{object}/associations\n\
  \  method: get\n  operationId: association-definitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/objects/{object}/records\n  method: post\n  operationId: create-record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/objects/{object}/records\n  method: get\n  operationId: list-records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/objects/{object}/records/{id}\n  method: get\n  operationId: get-record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/objects/{object}/records/{id}\n  method: patch\n  operationId: patch-record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/objects/{object}/records/{id}\n  method: put\n  operationId: put-record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/objects/{object}/records/{id}\n  method: delete\n  operationId: delete-record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/objects/{object}/records/filter\n  method: post\n  operationId: filter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/objects/{object}/records/batch-fetch\n  method: post\n  operationId: batch-fetch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sally/tasks/{taskId}/reassign-targets\n  method: get\n  operationId: task-reassign-targets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sally/tasks/{taskId}/reassign\n  method: patch\n  operationId: task-reassign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users\n  method: get\n  operationId: list-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{id}\n  method: get\n  operationId: get-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines\n  method: get\n  operationId: list-pipelines\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines/{id}\n  method: get\n  operationId: get-pipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dreamteam/agentic-access/dreamteam-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- AI Agents
- B2B
- MCP
---
