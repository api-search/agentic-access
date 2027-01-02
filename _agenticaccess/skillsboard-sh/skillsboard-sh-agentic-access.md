---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: skillsboard-sh-check-api-openapi.yml
  format: yaml
  label: Skills Board Check API
  slug: skillsboard-sh-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-check-api-openapi.yml
- filename: skillsboard-sh-health-api-openapi.yml
  format: yaml
  label: Skills Board Health API
  slug: skillsboard-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-health-api-openapi.yml
- filename: skillsboard-sh-mcp-api-openapi.yml
  format: yaml
  label: Skills Board MCP API
  slug: skillsboard-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-mcp-api-openapi.yml
- filename: skillsboard-sh-server-json-api-openapi.yml
  format: yaml
  label: Skills Board Server.json API
  slug: skillsboard-sh-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-server-json-api-openapi.yml
- filename: skillsboard-sh-well-known-api-openapi.yml
  format: yaml
  label: Skills Board .well Known API
  slug: skillsboard-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-well-known-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Skills Board Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Skills Board exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Skills Board
provider_slug: skillsboard-sh
slug: skillsboard-sh-agentic-access
source_filename: skillsboard-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/skillsboard-sh-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 1\n    connected: 9\n  by_consequence:\n    write: 1\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - skills:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /api/check\n  method: get\n  operationId: checkSkillRepository\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/oauth-authorization-server\n  method:\
  \ get\n  operationId: getAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getAgentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getArdCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - skills:read\n- path: /server.json\n  method: get\n  operationId: getMcpRegistryManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - skills:read\n"
source_yaml_url: https://artifacts.apis.io/skillsboard-sh/agentic-access/skillsboard-sh-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Skills Registry
- Open Source
- Developer Tools
---
