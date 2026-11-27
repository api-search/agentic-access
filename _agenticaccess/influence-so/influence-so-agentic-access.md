---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: influence-so-discovery-api-openapi.yml
  format: yaml
  label: Influence Discovery API
  slug: influence-so-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-discovery-api-openapi.yml
- filename: influence-so-markdown-api-openapi.yml
  format: yaml
  label: Influence Markdown API
  slug: influence-so-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-markdown-api-openapi.yml
- filename: influence-so-mcp-api-openapi.yml
  format: yaml
  label: Influence MCP API
  slug: influence-so-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-mcp-api-openapi.yml
- filename: influence-so-media-api-openapi.yml
  format: yaml
  label: Influence Media API
  slug: influence-so-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-media-api-openapi.yml
- filename: influence-so-navigation-api-openapi.yml
  format: yaml
  label: Influence Navigation API
  slug: influence-so-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-navigation-api-openapi.yml
- filename: influence-so-pages-api-openapi.yml
  format: yaml
  label: Influence Pages API
  slug: influence-so-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-pages-api-openapi.yml
- filename: influence-so-search-api-openapi.yml
  format: yaml
  label: Influence Search API
  slug: influence-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-search-api-openapi.yml
- filename: influence-so-tools-api-openapi.yml
  format: yaml
  label: Influence Tools API
  slug: influence-so-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influence-so/openapi/influence-so-tools-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Influence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Influence exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Influence
provider_slug: influence-so
slug: influence-so-agentic-access
source_filename: influence-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/influence-so-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/docs/pages.json\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/pages/{route}.json\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/navigation.json\n\
  \  method: get\n  operationId: getNavigation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/search\n  method: get\n  operationId: searchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{route}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /agent-readability.json\n  method: get\n  operationId: getAgentReadability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/influence-so/agentic-access/influence-so-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Social Media
- Artificial Intelligence
- Scheduling
- Marketing
- Automation
- Company
---
