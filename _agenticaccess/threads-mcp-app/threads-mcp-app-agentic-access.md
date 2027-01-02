---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: threads-mcp-app-authorization-api-openapi.yml
  format: yaml
  label: Threads MCP Authorization API
  slug: threads-mcp-app-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-authorization-api-openapi.yml
- filename: threads-mcp-app-discovery-api-openapi.yml
  format: yaml
  label: Threads MCP Discovery API
  slug: threads-mcp-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-discovery-api-openapi.yml
- filename: threads-mcp-app-mcp-api-openapi.yml
  format: yaml
  label: Threads MCP MCP API
  slug: threads-mcp-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threads-mcp-app/openapi/threads-mcp-app-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Threads MCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 14
overview: 'Threads MCP exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Threads MCP
provider_slug: threads-mcp-app
slug: threads-mcp-app-agentic-access
source_filename: threads-mcp-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/threads-mcp-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 1\n    connected: 13\n  by_consequence:\n    physical: 1\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - email\n    - offline_access\n    - openid\n    - profile\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration\n  method: get\n  operationId: getOpenIdConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: getMcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp\n\
  \  method: get\n  operationId: getMcpServerIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getAgentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/threads/SKILL.md\n  method: get\n  operationId: getThreadsSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/threads-writing/SKILL.md\n  method: get\n  operationId:\
  \ getThreadsWritingSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/threads-audit/SKILL.md\n  method: get\n  operationId: getThreadsAuditSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth.md\n  method: get\n  operationId: getAuthGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/threads-mcp-app/agentic-access/threads-mcp-app-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Company
- Threads
- MCP
- Artificial Intelligence
- Connector
---
