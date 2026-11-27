---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: mcp-tc-directory-api-openapi.yml
  format: yaml
  label: MCP Directory API
  slug: mcp-tc-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcp-tc/openapi/mcp-tc-directory-api-openapi.yml
- filename: mcp-tc-registry-api-openapi.yml
  format: yaml
  label: MCP Registry API
  slug: mcp-tc-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcp-tc/openapi/mcp-tc-registry-api-openapi.yml
- filename: mcp-tc-submit-api-openapi.yml
  format: yaml
  label: MCP Submit API
  slug: mcp-tc-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcp-tc/openapi/mcp-tc-submit-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MCP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'MCP exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MCP
provider_slug: mcp-tc
slug: mcp-tc-agentic-access
source_filename: mcp-tc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mcp-tc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v0.1/servers\n  method: get\n  operationId: list-servers-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.1/servers/{serverName}/versions\n  method: get\n  operationId: get-server-versions-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v0.1/servers/{serverName}/versions/{version}\n  method: get\n  operationId: get-server-version-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.1/ping\n  method: get\n  operationId: ping-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.1/health\n  method: get\n  operationId: get-health-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.1/version\n  method: get\n  operationId: get-version-v0.1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/index.json\n  method: get\n  operationId: get-search-index\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /i/{slug}.json\n  method: get\n  operationId: get-listing-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /i/{slug}.md\n  method: get\n  operationId: get-listing-markdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /i/{slug}/history.xml\n  method: get\n  operationId: get-listing-history-feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes.xml\n  method: get\n  operationId: get-changes-feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /submit\n  method: post\n  operationId: submit-server\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /s/{token}.json\n  method: get\n  operationId: get-submission-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mcp-tc/agentic-access/mcp-tc-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Directory
- Artificial Intelligence
- Tools
- Open Source
- Community
---
