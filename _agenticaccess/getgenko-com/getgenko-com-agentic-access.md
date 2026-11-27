---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: getgenko-com-analytics-api-openapi.yml
  format: yaml
  label: Genkō Analytics API
  slug: getgenko-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getgenko-com/openapi/getgenko-com-analytics-api-openapi.yml
- filename: getgenko-com-mcp-api-openapi.yml
  format: yaml
  label: Genkō MCP API
  slug: getgenko-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getgenko-com/openapi/getgenko-com-mcp-api-openapi.yml
- filename: getgenko-com-risk-api-openapi.yml
  format: yaml
  label: Genkō Risk API
  slug: getgenko-com-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getgenko-com/openapi/getgenko-com-risk-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Genkō Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Genkō exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Genkō
provider_slug: getgenko-com
slug: getgenko-com-agentic-access
source_filename: getgenko-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getgenko-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 1\n    connected: 5\n  by_consequence:\n    write: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp/status\n  method: get\n  operationId: getMcpStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools\n  method: get\n  operationId: listMcpTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/metrics\n  method: get\n  operationId: getMcpMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/risk/alerts\n  method: get\n  operationId: getRiskAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getgenko-com/agentic-access/getgenko-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Healthcare
- Scheduling
- Electronic Health Records
- Software-as-a-Service
- Clinics
---
