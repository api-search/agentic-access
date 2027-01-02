---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: typematchup-org-directory-api-openapi.yml
  format: yaml
  label: TypeMatchup Directory API
  slug: typematchup-org-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typematchup-org/openapi/typematchup-org-directory-api-openapi.yml
- filename: typematchup-org-mcp-api-openapi.yml
  format: yaml
  label: TypeMatchup MCP API
  slug: typematchup-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typematchup-org/openapi/typematchup-org-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TypeMatchup Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
operation_count: 3
overview: 'TypeMatchup exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TypeMatchup
provider_slug: typematchup-org
slug: typematchup-org-agentic-access
source_filename: typematchup-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/typematchup-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 1\n    acting: 2\n  by_consequence:\n    read: 1\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/search\n  method: get\n  operationId: searchPokemon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a\n  method: post\n  operationId: a2aMessageSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/typematchup-org/agentic-access/typematchup-org-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Pokemon
- Type Calculator
- Battle Simulator
- Team Builder
- AI Assistant
---
