---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: nirvanahq-com-analytics-api-openapi.yml
  format: yaml
  label: Nirvana Analytics API
  slug: nirvanahq-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-analytics-api-openapi.yml
- filename: nirvanahq-com-counts-api-openapi.yml
  format: yaml
  label: Nirvana Counts API
  slug: nirvanahq-com-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-counts-api-openapi.yml
- filename: nirvanahq-com-tags-api-openapi.yml
  format: yaml
  label: Nirvana Tags API
  slug: nirvanahq-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-tags-api-openapi.yml
- filename: nirvanahq-com-tasks-api-openapi.yml
  format: yaml
  label: Nirvana Tasks API
  slug: nirvanahq-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-tasks-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nirvana Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Nirvana exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nirvana
provider_slug: nirvanahq-com
slug: nirvanahq-com-agentic-access
source_filename: nirvanahq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nirvanahq-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tasks\n  method: get\n  operationId: v1GetTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: v1CreateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}\n  method: patch\n  operationId: v1UpdateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags\n  method: get\n  operationId: v1GetTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags/batch\n  method: post\n  operationId: v1CreateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tags/batch\n\
  \  method: patch\n  operationId: v1UpdateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics\n  method: get\n  operationId: v1GetAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/counts\n  method: get\n  operationId: v1GetCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nirvanahq-com/agentic-access/nirvanahq-com-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- To-Do
- Productivity
- Task Management
- Collaboration
- Cross-Platform
---
