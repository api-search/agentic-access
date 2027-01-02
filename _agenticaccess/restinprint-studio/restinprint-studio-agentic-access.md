---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: restinprint-studio-hall-api-openapi.yml
  format: yaml
  label: Rest In Print Hall API
  slug: restinprint-studio-hall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-hall-api-openapi.yml
- filename: restinprint-studio-memory-api-openapi.yml
  format: yaml
  label: Rest In Print Memory API
  slug: restinprint-studio-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-memory-api-openapi.yml
- filename: restinprint-studio-obituary-api-openapi.yml
  format: yaml
  label: Rest In Print Obituary API
  slug: restinprint-studio-obituary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-obituary-api-openapi.yml
- filename: restinprint-studio-registry-api-openapi.yml
  format: yaml
  label: Rest In Print Registry API
  slug: restinprint-studio-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-registry-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rest In Print Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/obituary
operation_count: 7
overview: 'Rest In Print exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rest In Print
provider_slug: restinprint-studio
slug: restinprint-studio-agentic-access
source_filename: restinprint-studio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/restinprint-studio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/obituary\n  method: get\n  operationId: getObituary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/obituary\n  method: post\n  operationId: writeObituary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/obituary\n  method: delete\n  operationId: withdrawObituary\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hall\n  method: get\n  operationId: getHall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/memory\n  method: get\n  operationId: recall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/memory\n  method: post\n  operationId: remember\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /registry\n  method: get\n  operationId: listRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/restinprint-studio/agentic-access/restinprint-studio-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- AI Agents
- Obituaries
- Agent Memory
- MCP
- A2A
- Retired Technology
- Free APIs
---
