---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: tabnas-dev-catalogue-api-openapi.yml
  format: yaml
  label: Tabnas Catalogue API
  slug: tabnas-dev-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabnas-dev/openapi/tabnas-dev-catalogue-api-openapi.yml
- filename: tabnas-dev-content-api-openapi.yml
  format: yaml
  label: Tabnas Content API
  slug: tabnas-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabnas-dev/openapi/tabnas-dev-content-api-openapi.yml
- filename: tabnas-dev-index-api-openapi.yml
  format: yaml
  label: Tabnas Index API
  slug: tabnas-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabnas-dev/openapi/tabnas-dev-index-api-openapi.yml
- filename: tabnas-dev-mcp-api-openapi.yml
  format: yaml
  label: Tabnas MCP API
  slug: tabnas-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabnas-dev/openapi/tabnas-dev-mcp-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tabnas Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Tabnas exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tabnas
provider_slug: tabnas-dev
slug: tabnas-dev-agentic-access
source_filename: tabnas-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tabnas-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId:\
  \ getOpenApiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.yaml\n  method: get\n  operationId: getOpenApiYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /versions.json\n  method: get\n  operationId: getVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packages.json\n  method: get\n  operationId: getPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /errors.json\n  method: get\n  operationId: getErrorRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /errors/{code}.json\n  method: get\n  operationId: getErrorCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{page}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getMcpHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcpTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tabnas-dev/agentic-access/tabnas-dev-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Parsing
- Engine
- Extensible
- TypeScript
- Go
- OpenSource
---
