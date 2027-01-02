---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: 2pr-io-discovery-api-openapi.yml
  format: yaml
  label: 2pr Discovery API
  slug: 2pr-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-discovery-api-openapi.yml
- filename: 2pr-io-mcp-api-openapi.yml
  format: yaml
  label: 2pr MCP API
  slug: 2pr-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-mcp-api-openapi.yml
- filename: 2pr-io-oauth-api-openapi.yml
  format: yaml
  label: 2pr OAuth API
  slug: 2pr-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-oauth-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 2pr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp
operation_count: 6
overview: '2pr exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 2pr
provider_slug: 2pr-io
slug: 2pr-io-agentic-access
source_filename: 2pr-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: generated\nsource: openapi/2pr-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    physical: 1\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: post\n  operationId: mcpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp\n- path: /api/oauth/register\n  method: post\n\
  \  operationId: oauthRegisterClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp\n- path: /api/oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - mcp\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /.well-known/oauth-authorization-server\n\
  \  method: get\n  operationId: authorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n"
source_yaml_url: https://artifacts.apis.io/2pr-io/agentic-access/2pr-io-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Artificial Intelligence
- LinkedIn
- Marketing
- Automation
- Software-as-a-Service
---
