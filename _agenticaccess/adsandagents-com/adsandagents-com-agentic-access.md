---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: adsandagents-com-agents-json-api-openapi.yml
  format: yaml
  label: Ads & Agents Agents.json API
  slug: adsandagents-com-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-agents-json-api-openapi.yml
- filename: adsandagents-com-fit-check-api-openapi.yml
  format: yaml
  label: Ads & Agents Fit Check API
  slug: adsandagents-com-fit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-fit-check-api-openapi.yml
- filename: adsandagents-com-mcp-api-openapi.yml
  format: yaml
  label: Ads & Agents MCP API
  slug: adsandagents-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-mcp-api-openapi.yml
- filename: adsandagents-com-well-known-api-openapi.yml
  format: yaml
  label: Ads & Agents .well Known API
  slug: adsandagents-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsandagents-com/openapi/adsandagents-com-well-known-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ads & Agents Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Ads & Agents exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ads & Agents
provider_slug: adsandagents-com
slug: adsandagents-com-agentic-access
source_filename: adsandagents-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/adsandagents-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fit-check\n  method: post\n  operationId: checkFit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents.json\n  method: get\n  operationId: getFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/adsandagents-com/agentic-access/adsandagents-com-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Company
- Marketing
- Advertising
- AI Agents
- MCP
- A2A
- United Kingdom
---
