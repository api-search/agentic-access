---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: buildertrend-authentication-api-openapi.yml
  format: yaml
  label: Buildertrend Authentication API
  slug: buildertrend-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-authentication-api-openapi.yml
- filename: buildertrend-jobs-api-openapi.yml
  format: yaml
  label: Buildertrend Jobs API
  slug: buildertrend-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-jobs-api-openapi.yml
- filename: buildertrend-tasks-api-openapi.yml
  format: yaml
  label: Buildertrend Tasks API
  slug: buildertrend-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-tasks-api-openapi.yml
- filename: buildertrend-utility-api-openapi.yml
  format: yaml
  label: Buildertrend Utility API
  slug: buildertrend-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildertrend/openapi/buildertrend-utility-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Buildertrend Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Buildertrend exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Buildertrend
provider_slug: buildertrend
slug: buildertrend-agentic-access
source_filename: buildertrend-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/buildertrend-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 4\n    connected: 7\n  by_consequence:\n    write: 4\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /token\n  method: post\n  operationId: getToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}\n  method: patch\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n\
  \  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/templates\n  method: get\n  operationId: listJobTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{jobId}/users\n  method: get\n  operationId:\
  \ listJobUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hello\n  method: get\n  operationId: hello\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/buildertrend/agentic-access/buildertrend-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Construction
- Construction Management
- Residential Construction
- Home Builders
- Remodeling
- Specialty Contractors
- Project Management
- Job Costing
- Estimating
- Scheduling
- CRM
- Proposals
- Change Orders
- Purchase Orders
- Invoicing
- Client Portal
- Subcontractor Portal
- Mobile App
- Software-as-a-Service
- Vertical SaaS
- Construction Technology
---
