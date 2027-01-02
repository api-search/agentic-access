---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: xcut-ai-claude-api-openapi.yml
  format: yaml
  label: XCut AI Claude API
  slug: xcut-ai-claude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-claude-api-openapi.yml
- filename: xcut-ai-healthz-api-openapi.yml
  format: yaml
  label: XCut AI Healthz API
  slug: xcut-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-healthz-api-openapi.yml
- filename: xcut-ai-mcp-api-openapi.yml
  format: yaml
  label: XCut AI MCP API
  slug: xcut-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-mcp-api-openapi.yml
- filename: xcut-ai-well-known-api-openapi.yml
  format: yaml
  label: XCut AI .well Known API
  slug: xcut-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcut-ai/openapi/xcut-ai-well-known-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: XCut AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'XCut AI exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: XCut AI
provider_slug: xcut-ai
slug: xcut-ai-agentic-access
source_filename: xcut-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xcut-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - xcut.read\n    - xcut.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claude/mcp\n  method: post\n  operationId: mcpClaude\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - xcut.read\n    - xcut.write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xcut-ai/agentic-access/xcut-ai-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Artificial Intelligence
- Content Creation
- Marketing
- Social Media
- Automation
- Company
---
