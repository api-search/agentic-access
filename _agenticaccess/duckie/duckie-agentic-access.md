---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: duckie-agents-api-openapi.yml
  format: yaml
  label: Duckie Agents API
  slug: duckie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-agents-api-openapi.yml
- filename: duckie-guardrails-api-openapi.yml
  format: yaml
  label: Duckie Guardrails API
  slug: duckie-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guardrails-api-openapi.yml
- filename: duckie-guidelines-api-openapi.yml
  format: yaml
  label: Duckie Guidelines API
  slug: duckie-guidelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guidelines-api-openapi.yml
- filename: duckie-runbooks-api-openapi.yml
  format: yaml
  label: Duckie Runbooks API
  slug: duckie-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runbooks-api-openapi.yml
- filename: duckie-runs-api-openapi.yml
  format: yaml
  label: Duckie Runs API
  slug: duckie-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runs-api-openapi.yml
- filename: duckie-tools-api-openapi.yml
  format: yaml
  label: Duckie Tools API
  slug: duckie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-tools-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Duckie Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Duckie exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Duckie
provider_slug: duckie
slug: duckie-agentic-access
source_filename: duckie-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/duckie-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/runs\n  method: get\n  operationId: listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{run_id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/tool-options\n  method: get\n  operationId: listRunToolOptions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{tool_id}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agent_id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/guidelines\n  method: get\n  operationId: listGuidelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guidelines/{guideline_id}\n  method: get\n  operationId: getGuideline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guardrails\n  method: get\n  operationId: listGuardrails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guardrails/{guardrail_id}\n  method: get\n  operationId: getGuardrail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runbooks\n  method: get\n  operationId: listRunbooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runbooks/{runbook_id}\n  method: get\n  operationId: getRunbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/duckie/agentic-access/duckie-agentic-access.yml
summary_line: 13 operations
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Support
- Help Desk
- MCP
- Automation
---
