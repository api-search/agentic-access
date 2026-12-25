---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: pangram-pangram-file-upload-api-api-openapi.yml
  format: yaml
  label: Pangram Pangram File Upload API
  slug: pangram-pangram-file-upload-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-pangram-file-upload-api-api-openapi.yml
- filename: pangram-video-tasks-api-openapi.yml
  format: yaml
  label: Pangram Video tasks API
  slug: pangram-video-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-video-tasks-api-openapi.yml
consequence_counts:
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pangram Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Pangram exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pangram
provider_slug: pangram
slug: pangram-agentic-access
source_filename: pangram-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/pangram-file-upload-openapi.yml, openapi/pangram-video-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 2\n    connected: 1\n  by_consequence:\n    write: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: post\n  operationId: uploadFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/tasks\n  method: post\n  operationId: submitVideoTask\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/tasks/{task_id}\n  method: get\n  operationId: getVideoTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pangram/agentic-access/pangram-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Company
- AI Detection
- Artificial Intelligence
- Content Authenticity
- Education
- Machine Learning
- REST API
---
