---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: plansend-io-channels-api-openapi.yml
  format: yaml
  label: PlanSend Channels API
  slug: plansend-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-channels-api-openapi.yml
- filename: plansend-io-jobs-api-openapi.yml
  format: yaml
  label: PlanSend Jobs API
  slug: plansend-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-jobs-api-openapi.yml
- filename: plansend-io-media-api-openapi.yml
  format: yaml
  label: PlanSend Media API
  slug: plansend-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-media-api-openapi.yml
- filename: plansend-io-metrics-api-openapi.yml
  format: yaml
  label: PlanSend Metrics API
  slug: plansend-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-metrics-api-openapi.yml
- filename: plansend-io-plansend-rest-api-api-openapi.yml
  format: yaml
  label: PlanSend PlanSend REST API
  slug: plansend-io-plansend-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-plansend-rest-api-api-openapi.yml
- filename: plansend-io-posts-api-openapi.yml
  format: yaml
  label: PlanSend Posts API
  slug: plansend-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-posts-api-openapi.yml
- filename: plansend-io-workspaces-api-openapi.yml
  format: yaml
  label: PlanSend Workspaces API
  slug: plansend-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-workspaces-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PlanSend Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'PlanSend exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PlanSend
provider_slug: plansend-io
slug: plansend-io-agentic-access
source_filename: plansend-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/plansend-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces\n  method: post\n\
  \  operationId: createWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: post\n  operationId: uploadMediaByUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: createPostDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n\
  \  method: patch\n  operationId: updatePostDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/request-approval\n  method: post\n  operationId: requestPostApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/approve\n  method: post\n  operationId: approvePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/schedule\n  method: post\n  operationId: schedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - agent\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: listPublishJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: listPostMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/plansend-io/agentic-access/plansend-io-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Company
- Social Media
- Scheduling
- Content Approval
- Marketing Agencies
- MCP
- AI Agents
- Publishing
---
