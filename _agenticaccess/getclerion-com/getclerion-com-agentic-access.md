---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: getclerion-com-deploys-api-openapi.yml
  format: yaml
  label: Clerion Deploys API
  slug: getclerion-com-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-deploys-api-openapi.yml
- filename: getclerion-com-discovery-api-openapi.yml
  format: yaml
  label: Clerion Discovery API
  slug: getclerion-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-discovery-api-openapi.yml
- filename: getclerion-com-mcp-api-openapi.yml
  format: yaml
  label: Clerion MCP API
  slug: getclerion-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clerion Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/deploys
operation_count: 4
overview: 'Clerion exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clerion
provider_slug: getclerion-com
slug: getclerion-com-agentic-access
source_filename: getclerion-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/getclerion-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 2\n    connected: 2\n  by_consequence:\n    physical: 1\n    write: 1\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/deploys\n  method: post\n  operationId: recordDeploy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - analytics:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getclerion-com/agentic-access/getclerion-com-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Artificial Intelligence
- Analytics
- Website Intelligence
- Founders
- Marketing
---
