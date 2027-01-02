---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: peptidal-ai-health-json-api-openapi.yml
  format: yaml
  label: Peptidal Health.json API
  slug: peptidal-ai-health-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-health-json-api-openapi.yml
- filename: peptidal-ai-mcp-api-openapi.yml
  format: yaml
  label: Peptidal MCP API
  slug: peptidal-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-mcp-api-openapi.yml
- filename: peptidal-ai-well-known-api-openapi.yml
  format: yaml
  label: Peptidal .well Known API
  slug: peptidal-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-well-known-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Peptidal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Peptidal exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Peptidal
provider_slug: peptidal-ai
slug: peptidal-ai-agentic-access
source_filename: peptidal-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/peptidal-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 1\n    connected: 2\n  by_consequence:\n    write: 1\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/peptidal-ai/agentic-access/peptidal-ai-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Company
- Peptides
- Pharmaceuticals
- Regulatory Compliance
- MCP
- A2A
- Agentic Commerce
- x402
---
