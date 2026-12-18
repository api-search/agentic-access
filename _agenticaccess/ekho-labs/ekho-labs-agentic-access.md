---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: ekho-labs-mcp-api-openapi.yml
  format: yaml
  label: Ekho Labs MCP API
  slug: ekho-labs-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho-labs/openapi/ekho-labs-mcp-api-openapi.yml
- filename: ekho-labs-status-api-openapi.yml
  format: yaml
  label: Ekho Labs Status API
  slug: ekho-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ekho-labs/openapi/ekho-labs-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ekho Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 4
overview: 'Ekho Labs exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ekho Labs
provider_slug: ekho-labs
slug: ekho-labs-agentic-access
source_filename: ekho-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/ekho-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 1\n    connected: 3\n  by_consequence:\n    physical: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: publicWebsiteMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: options\n  operationId: publicWebsiteMcpPreflight\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: publicReadingAssetStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: head\n  operationId: publicReadingAssetStatusHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ekho-labs/agentic-access/ekho-labs-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Company
- Inventory Planning
- Replenishment
- Supply Chain
- Logistics
- Freight
- AI Agents
- MCP
---
