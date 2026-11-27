---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur Caspar Manufaktur API – Materialien, NLWeb Und Projektübergaben API
  slug: caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-caspar-manufaktur-api-materialien-nlweb-und-projekt-bergaben-api-openapi.yml
- filename: caspar-manufaktur-de-health-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur Health API
  slug: caspar-manufaktur-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-health-api-openapi.yml
- filename: caspar-manufaktur-de-mcp-api-openapi.yml
  format: yaml
  label: Caspar Manufaktur MCP API
  slug: caspar-manufaktur-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caspar-manufaktur-de/openapi/caspar-manufaktur-de-mcp-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Caspar Manufaktur Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Caspar Manufaktur exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Caspar Manufaktur
provider_slug: caspar-manufaktur-de
slug: caspar-manufaktur-de-agentic-access
source_filename: caspar-manufaktur-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/caspar-manufaktur-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /wp-json/nlweb/v1/ask\n  method: get\n  operationId: askQuestion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/nlweb/v1/ask\n  method: post\n  operationId: askQuestionPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/nlweb/v1/ask/stream\n  method: get\n  operationId: askQuestionStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n  method: get\n  operationId: getMcpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/caspar-agent/v1/materials\n  method: get\n  operationId: listMaterials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/caspar-agent/v1/materials/recommendation\n  method: get\n  operationId: recommendMaterial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/caspar-agent/v1/handoffs\n  method: post\n  operationId: createProjectHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/caspar-agent/v1/company\n  method: get\n  operationId: getCompanyInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/caspar-manufaktur-de/agentic-access/caspar-manufaktur-de-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- Manufacturing
- Wallpaper
- Digital Printing
- Interior Design
- B2B
- White Label
- Germany
- MCP
- AI Agents
---
