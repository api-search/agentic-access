---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: movemate-app-health-api-openapi.yml
  format: yaml
  label: MoveMate Health API
  slug: movemate-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-health-api-openapi.yml
- filename: movemate-app-mcp-api-openapi.yml
  format: yaml
  label: MoveMate MCP API
  slug: movemate-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-mcp-api-openapi.yml
- filename: movemate-app-oauth-api-openapi.yml
  format: yaml
  label: MoveMate OAuth API
  slug: movemate-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/movemate-app/openapi/movemate-app-oauth-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MoveMate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'MoveMate exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MoveMate
provider_slug: movemate-app
slug: movemate-app-agentic-access
source_filename: movemate-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/movemate-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 1\n    connected: 3\n  by_consequence:\n    write: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - library:read\n    - profile:read\n    - stats:read\n    - workouts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n\
  \  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - library:read\n    - profile:read\n    - stats:read\n    - workouts:write\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - library:read\n    - profile:read\n    - stats:read\n    - workouts:write\n- path: /_health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - library:read\n    - profile:read\n    - stats:read\n    - workouts:write\n"
source_yaml_url: https://artifacts.apis.io/movemate-app/agentic-access/movemate-app-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Fitness
- Artificial Intelligence
- Workouts
- Health
- Mobile
---
