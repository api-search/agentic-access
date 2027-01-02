---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: skillagent-dev-ai-api-openapi.yml
  format: yaml
  label: SkillAgent AI API
  slug: skillagent-dev-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-ai-api-openapi.yml
- filename: skillagent-dev-badge-api-openapi.yml
  format: yaml
  label: SkillAgent Badge API
  slug: skillagent-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-badge-api-openapi.yml
- filename: skillagent-dev-health-api-openapi.yml
  format: yaml
  label: SkillAgent Health API
  slug: skillagent-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-health-api-openapi.yml
- filename: skillagent-dev-skills-api-openapi.yml
  format: yaml
  label: SkillAgent Skills API
  slug: skillagent-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-skills-api-openapi.yml
- filename: skillagent-dev-trending-api-openapi.yml
  format: yaml
  label: SkillAgent Trending API
  slug: skillagent-dev-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillagent-dev/openapi/skillagent-dev-trending-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SkillAgent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'SkillAgent exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SkillAgent
provider_slug: skillagent-dev
slug: skillagent-dev-agentic-access
source_filename: skillagent-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/skillagent-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/skills\n  method: get\n  operationId: listSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai/search\n  method: get\n  operationId: semanticSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trending\n  method: get\n  operationId: listTrending\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skillagent-dev/agentic-access/skillagent-dev-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Directory
- Search
---
