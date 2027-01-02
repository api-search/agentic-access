---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: damistudio-io-run-actor-api-openapi.yml
  format: yaml
  label: Dami's Studio Run Actor API
  slug: damistudio-io-run-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/damistudio-io/openapi/damistudio-io-run-actor-api-openapi.yml
consequence_counts:
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dami's Studio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Dami''s Studio exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dami's Studio
provider_slug: damistudio-io
slug: damistudio-io-agentic-access
source_filename: damistudio-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/damistudio-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /acts/dami_studio~research-mcp-server/run-sync-get-dataset-items\n  method: post\n  operationId: run-sync-get-dataset-items-dami_studio-research-mcp-server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acts/dami_studio~research-mcp-server/runs\n  method:\
  \ post\n  operationId: runs-sync-dami_studio-research-mcp-server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acts/dami_studio~research-mcp-server/run-sync\n  method: post\n  operationId: run-sync-dami_studio-research-mcp-server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/damistudio-io/agentic-access/damistudio-io-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Company
- MCP
- Research
- Web Scraping
- Apify
- Open Data
- Public Records
- AI Agents
---
