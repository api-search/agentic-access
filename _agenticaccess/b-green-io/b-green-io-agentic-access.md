---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: b-green-io-ask-api-openapi.yml
  format: yaml
  label: B-Green Ventures Ask API
  slug: b-green-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b-green-io/openapi/b-green-io-ask-api-openapi.yml
- filename: b-green-io-mcp-api-openapi.yml
  format: yaml
  label: B-Green Ventures MCP API
  slug: b-green-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b-green-io/openapi/b-green-io-mcp-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: B-Green Ventures Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'B-Green Ventures exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: B-Green Ventures
provider_slug: b-green-io
slug: b-green-io-agentic-access
source_filename: b-green-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/b-green-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: get\n  operationId: askPublishedWebsiteGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askPublishedWebsitePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId:\
  \ callWebsiteMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/b-green-io/agentic-access/b-green-io-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Venture Builder
- Legal Tech
- Human Resources
- MCP
- NLWeb
- Spain
---
