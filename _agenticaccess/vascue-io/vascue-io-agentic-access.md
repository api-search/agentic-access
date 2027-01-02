---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: vascue-io-agent-documents-api-openapi.yml
  format: yaml
  label: Vascue Agent Documents API
  slug: vascue-io-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-agent-documents-api-openapi.yml
- filename: vascue-io-crawl-api-openapi.yml
  format: yaml
  label: Vascue Crawl API
  slug: vascue-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-crawl-api-openapi.yml
- filename: vascue-io-discovery-api-openapi.yml
  format: yaml
  label: Vascue Discovery API
  slug: vascue-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-discovery-api-openapi.yml
- filename: vascue-io-pages-api-openapi.yml
  format: yaml
  label: Vascue Pages API
  slug: vascue-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-pages-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vascue Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Vascue exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vascue
provider_slug: vascue-io
slug: vascue-io-agentic-access
source_filename: vascue-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vascue-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims-automation.md\n  method: get\n  operationId: getClaimsAutomationDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-agents.md\n  method: get\n  operationId: getAiAgentsDoc\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-search.json\n  method: get\n  operationId: getAiSearchDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getAgentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/security.txt\n  method: get\n  operationId: getSecurityTxt\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobotsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{page}\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vascue-io/agentic-access/vascue-io-agentic-access.yml
summary_line: 11 operations
tags:
- Healthcare
- Artificial Intelligence
- Automation
- Platform
---
