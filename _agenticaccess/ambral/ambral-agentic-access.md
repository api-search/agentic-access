---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: ambral-inference-api-openapi.yml
  format: yaml
  label: Ambral Inference API
  slug: ambral-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-inference-api-openapi.yml
- filename: ambral-messages-api-openapi.yml
  format: yaml
  label: Ambral Messages API
  slug: ambral-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-messages-api-openapi.yml
- filename: ambral-runs-api-openapi.yml
  format: yaml
  label: Ambral Runs API
  slug: ambral-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambral/openapi/ambral-runs-api-openapi.yml
consequence_counts:
  read: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ambral Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Ambral exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ambral
provider_slug: ambral
slug: ambral-agentic-access
source_filename: ambral-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/ambral-gateway-openapi.yml, openapi/ambral-report-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    write: 5\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: inference.chatCompletions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: inference.models\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: messages.messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/v1/runs\n  method: post\n  operationId: runs.open\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/v1/runs/{run}/reports\n  method: post\n  operationId: runs.report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/v1/runs/{run}/close\n  method: post\n  operationId: runs.close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ambral/agentic-access/ambral-agentic-access.yml
summary_line: 6 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Inference
- Model Routing
- Evaluation
- Prompt Optimization
- AI Agents
---
