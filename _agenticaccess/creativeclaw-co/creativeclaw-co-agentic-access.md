---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: creativeclaw-co-health-api-openapi.yml
  format: yaml
  label: CreativeClaw Health API
  slug: creativeclaw-co-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeclaw-co/openapi/creativeclaw-co-health-api-openapi.yml
- filename: creativeclaw-co-mcp-api-openapi.yml
  format: yaml
  label: CreativeClaw MCP API
  slug: creativeclaw-co-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeclaw-co/openapi/creativeclaw-co-mcp-api-openapi.yml
- filename: creativeclaw-co-oauth-api-openapi.yml
  format: yaml
  label: CreativeClaw OAuth API
  slug: creativeclaw-co-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativeclaw-co/openapi/creativeclaw-co-oauth-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CreativeClaw Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'CreativeClaw exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CreativeClaw
provider_slug: creativeclaw-co
slug: creativeclaw-co-agentic-access
source_filename: creativeclaw-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/creativeclaw-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    write: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email\n    - profile\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - profile\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - profile\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - profile\n- path: /.well-known/openid-configuration\n  method: get\n  operationId: getOpenIdConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n \
  \   - email\n    - profile\n"
source_yaml_url: https://artifacts.apis.io/creativeclaw-co/agentic-access/creativeclaw-co-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Video Generation
- Audio
- MCP
- Marketing
---
