---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: swarmnest-ai-agent-skills-api-openapi.yml
  format: yaml
  label: Swarmnest Agent Skills API
  slug: swarmnest-ai-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-agent-skills-api-openapi.yml
- filename: swarmnest-ai-agent-skills-json-api-openapi.yml
  format: yaml
  label: Swarmnest Agent Skills.json API
  slug: swarmnest-ai-agent-skills-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-agent-skills-json-api-openapi.yml
- filename: swarmnest-ai-agent-templates-api-openapi.yml
  format: yaml
  label: Swarmnest Agent Templates API
  slug: swarmnest-ai-agent-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-agent-templates-api-openapi.yml
- filename: swarmnest-ai-agent-templates-json-api-openapi.yml
  format: yaml
  label: Swarmnest Agent Templates.json API
  slug: swarmnest-ai-agent-templates-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-agent-templates-json-api-openapi.yml
- filename: swarmnest-ai-categories-json-api-openapi.yml
  format: yaml
  label: Swarmnest Categories.json API
  slug: swarmnest-ai-categories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-categories-json-api-openapi.yml
- filename: swarmnest-ai-directory-api-openapi.yml
  format: yaml
  label: Swarmnest Directory API
  slug: swarmnest-ai-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-directory-api-openapi.yml
- filename: swarmnest-ai-directory-json-api-openapi.yml
  format: yaml
  label: Swarmnest Directory.json API
  slug: swarmnest-ai-directory-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-directory-json-api-openapi.yml
- filename: swarmnest-ai-mcp-api-openapi.yml
  format: yaml
  label: Swarmnest MCP API
  slug: swarmnest-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-mcp-api-openapi.yml
- filename: swarmnest-ai-products-json-api-openapi.yml
  format: yaml
  label: Swarmnest Products.json API
  slug: swarmnest-ai-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-products-json-api-openapi.yml
- filename: swarmnest-ai-search-api-openapi.yml
  format: yaml
  label: Swarmnest Search API
  slug: swarmnest-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-search-api-openapi.yml
- filename: swarmnest-ai-use-cases-json-api-openapi.yml
  format: yaml
  label: Swarmnest Use Cases.json API
  slug: swarmnest-ai-use-cases-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmnest-ai/openapi/swarmnest-ai-use-cases-json-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swarmnest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Swarmnest exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swarmnest
provider_slug: swarmnest-ai
slug: swarmnest-ai-agentic-access
source_filename: swarmnest-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/swarmnest-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/directory.json\n  method: get\n  operationId: listDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/directory/{slug}.json\n  method: get\n  operationId: getEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n\
  \  method: get\n  operationId: searchDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories.json\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/use-cases.json\n  method: get\n  operationId: listUseCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-templates.json\n  method: get\n  operationId: listAgentTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-templates/{slug}.json\n  method: get\n  operationId: getAgentTemplate\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products.json\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-skills.json\n  method: get\n  operationId: listAgentSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-skills/platform/{platform}.json\n  method: get\n  operationId: listAgentSkillsByPlatform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-skills/category/{category}.json\n  method: get\n  operationId: listAgentSkillsByCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-skills/format/{format}.json\n  method: get\n  operationId: listAgentSkillsByFormat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-skills/{slug}.json\n  method: get\n  operationId: getAgentSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /directory.json\n  method: get\n  operationId: directoryJson\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swarmnest-ai/agentic-access/swarmnest-ai-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Company
- AI Agents
- MCP
- Agent Skills
- Directory
- A2A
- Developer Tools
---
