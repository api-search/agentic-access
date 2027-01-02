---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: opencrawl-ask-api-openapi.yml
  format: yaml
  label: OpenCrawl Ask API
  slug: opencrawl-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrawl/openapi/opencrawl-ask-api-openapi.yml
- filename: opencrawl-mcp-api-openapi.yml
  format: yaml
  label: OpenCrawl MCP API
  slug: opencrawl-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrawl/openapi/opencrawl-mcp-api-openapi.yml
consequence_counts:
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenCrawl Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'OpenCrawl exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenCrawl
provider_slug: opencrawl
slug: opencrawl-agentic-access
source_filename: opencrawl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/opencrawl-agent-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 1\n    acting: 2\n  by_consequence:\n    read: 1\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/opencrawl/agentic-access/opencrawl-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Company
- AI Agents
- Coding Agents
- MCP
- Agent Memory
- Developer Tools
- Search
- Open Source
- Self-Hosted
- Collaboration
---
