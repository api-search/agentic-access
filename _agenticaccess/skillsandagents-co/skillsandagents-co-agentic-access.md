---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: skillsandagents-co-agents-api-openapi.yml
  format: yaml
  label: Skills & Agents Agents API
  slug: skillsandagents-co-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-agents-api-openapi.yml
- filename: skillsandagents-co-index-json-api-openapi.yml
  format: yaml
  label: Skills & Agents Index.json API
  slug: skillsandagents-co-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-index-json-api-openapi.yml
- filename: skillsandagents-co-plugins-api-openapi.yml
  format: yaml
  label: Skills & Agents Plugins API
  slug: skillsandagents-co-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-plugins-api-openapi.yml
- filename: skillsandagents-co-search-api-openapi.yml
  format: yaml
  label: Skills & Agents Search API
  slug: skillsandagents-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-search-api-openapi.yml
- filename: skillsandagents-co-skills-api-openapi.yml
  format: yaml
  label: Skills & Agents Skills API
  slug: skillsandagents-co-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-skills-api-openapi.yml
- filename: skillsandagents-co-well-known-api-openapi.yml
  format: yaml
  label: Skills & Agents .well Known API
  slug: skillsandagents-co-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsandagents-co/openapi/skillsandagents-co-well-known-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Skills & Agents Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Skills & Agents exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Skills & Agents
provider_slug: skillsandagents-co
slug: skillsandagents-co-agentic-access
source_filename: skillsandagents-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/skillsandagents-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: listIndexes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/index.json\n  method: get\n  operationId: listSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/index.json\n  method: get\n  operationId: listAgents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plugins/index.json\n  method: get\n  operationId: listPlugins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getAiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skillsandagents-co/agentic-access/skillsandagents-co-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- AI Agents
- Agent Skills
- Claude
- Plugins
- MCP
- Catalog
---
