---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: hsdmj-com-agent-connect-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Agent connect API
  slug: hsdmj-com-agent-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-agent-connect-api-openapi.yml
- filename: hsdmj-com-eftnix-agent-hire-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Eftnix Agent Hire API
  slug: hsdmj-com-eftnix-agent-hire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-eftnix-agent-hire-api-openapi.yml
- filename: hsdmj-com-system-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology System API
  slug: hsdmj-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-system-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Siddiqiya Technology Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /hire/jobs/{id}/actions
operation_count: 12
overview: 'Siddiqiya Technology exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Siddiqiya Technology
provider_slug: hsdmj-com
slug: hsdmj-com-agentic-access
source_filename: hsdmj-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/hsdmj-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/capabilities\n  method: get\n  operationId: getHireCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/capabilities/{id}\n\
  \  method: get\n  operationId: getHireCapability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/me\n  method: get\n  operationId: getHireMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/jobs\n  method: post\n  operationId: createHireJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hire/jobs\n  method: get\n  operationId: listHireJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/jobs/{id}\n  method: get\n  operationId:\
  \ getHireJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hire/jobs/{id}/actions\n  method: post\n  operationId: actOnHireJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /agents/connect\n  method: post\n  operationId: startAgentConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/connect/token\n  method: post\n  operationId: pollAgentConnect\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /postman.json\n  method: get\n  operationId: getPostmanCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hsdmj-com/agentic-access/hsdmj-com-agentic-access.yml
summary_line: 12 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- A2A
- MCP
- Content Generation
- Translation
- Point-of-Sale
- Bangladesh
---
