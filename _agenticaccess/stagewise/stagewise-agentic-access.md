---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: stagewise-discovery-api-openapi.yml
  format: yaml
  label: stagewise Discovery API
  slug: stagewise-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stagewise/openapi/stagewise-discovery-api-openapi.yml
- filename: stagewise-markdown-api-openapi.yml
  format: yaml
  label: stagewise Markdown API
  slug: stagewise-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stagewise/openapi/stagewise-markdown-api-openapi.yml
- filename: stagewise-navigation-api-openapi.yml
  format: yaml
  label: stagewise Navigation API
  slug: stagewise-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stagewise/openapi/stagewise-navigation-api-openapi.yml
- filename: stagewise-pages-api-openapi.yml
  format: yaml
  label: stagewise Pages API
  slug: stagewise-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stagewise/openapi/stagewise-pages-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: stagewise Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'stagewise exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: stagewise
provider_slug: stagewise
slug: stagewise-agentic-access
source_filename: stagewise-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/stagewise-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/docs/pages.json\n  method: get\n  operationId: listPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/pages/{route}.json\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/navigation.json\n  method: get\n  operationId:\
  \ getNavigation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{route}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-readability.json\n  method: get\n  operationId: getAgentReadability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stagewise/agentic-access/stagewise-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Artificial Intelligence
- AI Agents
- Developer Tools
- IDE
- Open Source
- Y Combinator
---
