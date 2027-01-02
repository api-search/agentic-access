---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: gildara-io-briefs-api-openapi.yml
  format: yaml
  label: Gildara Briefs API
  slug: gildara-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-briefs-api-openapi.yml
- filename: gildara-io-prompts-api-openapi.yml
  format: yaml
  label: Gildara Prompts API
  slug: gildara-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gildara-io/openapi/gildara-io-prompts-api-openapi.yml
consequence_counts:
  read: 4
  safety-critical: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Gildara Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /briefs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /briefs/{briefId}/dispatch
operation_count: 9
overview: 'Gildara exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gildara
provider_slug: gildara-io
slug: gildara-io-agentic-access
source_filename: gildara-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/gildara-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 3\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompts\n  method: post\n  operationId: createPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{promptId}\n  method: get\n  operationId: getPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompts/{promptId}/append\n  method: post\n  operationId: appendToPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /briefs\n  method: get\n  operationId: listBriefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefs\n  method: post\n  operationId: createBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /briefs/{briefId}\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /briefs/{briefId}/dispatch\n  method: post\n  operationId: dispatchBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /briefs/{briefId}/results\n  method: post\n  operationId: submitBriefResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gildara-io/agentic-access/gildara-io-agentic-access.yml
summary_line: 9 operations · 5 acting · 2 human-in-the-loop
tags:
- Company
- Prompt Management
- AI Agents
- MCP
- Prompt Engineering
- Agent Infrastructure
- LLM Operations
---
