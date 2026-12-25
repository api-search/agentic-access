---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: spine-ai-canvas-api-openapi.yml
  format: yaml
  label: Spine AI Canvas API
  slug: spine-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-canvas-api-openapi.yml
- filename: spine-ai-runs-api-openapi.yml
  format: yaml
  label: Spine AI Runs API
  slug: spine-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-runs-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spine AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Spine AI exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spine AI
provider_slug: spine-ai
slug: spine-ai-agentic-access
source_filename: spine-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/spine-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    write: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/run\n  method: post\n  operationId: createRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run/{run_id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvas/{canvas_id}/dag\n  method: get\n  operationId: getCanvasDag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvas/{canvas_id}/tasks\n  method: get\n  operationId: getCanvasTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/canvas/{canvas_id}/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spine-ai/agentic-access/spine-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- Multi-Agent Systems
- Deep Research
- Workflow Automation
- Document Generation
---
