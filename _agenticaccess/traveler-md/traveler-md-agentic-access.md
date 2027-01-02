---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: traveler-md-discovery-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. Discovery API
  slug: traveler-md-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-discovery-api-openapi.yml
- filename: traveler-md-mcp-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. MCP API
  slug: traveler-md-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-mcp-api-openapi.yml
- filename: traveler-md-oauth-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. OAuth API
  slug: traveler-md-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-oauth-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: TravelAI Solutions Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 8
overview: 'TravelAI Solutions Inc. exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TravelAI Solutions Inc.
provider_slug: traveler-md
slug: traveler-md-agentic-access
source_filename: traveler-md-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/traveler-md-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 4\n    connected: 4\n  by_consequence:\n    physical: 1\n    read: 4\n    write: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /mcp\n  method: post\n  operationId: callMcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n\
  \  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/register\n  method: post\n  operationId: registerOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/authorize\n  method: get\n  operationId: startOAuthAuthorization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/token\n  method: post\n  operationId: exchangeOAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/revoke\n  method: post\n  operationId: revokeOAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/oauth/jwks.json\n  method: get\n  operationId: getOAuthJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/traveler-md/agentic-access/traveler-md-agentic-access.yml
summary_line: 8 operations · 4 acting · 1 human-in-the-loop
tags:
- Travel
- Artificial Intelligence
- Memory
- Platform
---
