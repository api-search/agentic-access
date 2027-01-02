---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: rollout-network-a2a-api-openapi.yml
  format: yaml
  label: RolloutMap A2a API
  slug: rollout-network-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollout-network/openapi/rollout-network-a2a-api-openapi.yml
- filename: rollout-network-agents-api-openapi.yml
  format: yaml
  label: RolloutMap Agents API
  slug: rollout-network-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollout-network/openapi/rollout-network-agents-api-openapi.yml
- filename: rollout-network-mcp-api-openapi.yml
  format: yaml
  label: RolloutMap MCP API
  slug: rollout-network-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rollout-network/openapi/rollout-network-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RolloutMap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agents/api/contact-requests
operation_count: 9
overview: 'RolloutMap exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RolloutMap
provider_slug: rollout-network
slug: rollout-network-agentic-access
source_filename: rollout-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/rollout-network-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    physical: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /agents/api/projects\n  method: get\n  operationId: search_projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/api/projects/{id}\n  method: get\n  operationId: get_project\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /agents/api/services\n  method: get\n  operationId: list_services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/api/countries\n  method: get\n  operationId: list_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/api/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/api/contact\n  method: get\n  operationId: get_contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/api/contact-requests\n  method: post\n  operationId: send_contact_request\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rollout-network/agentic-access/rollout-network-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Public Procurement
- Tenders
- Telecommunications
- Fiber
- 5G
- Market Intelligence
- MCP
- A2A
---
