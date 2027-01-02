---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: waj-ai-a2a-api-openapi.yml
  format: yaml
  label: WAJ A2a API
  slug: waj-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-a2a-api-openapi.yml
- filename: waj-ai-blog-api-openapi.yml
  format: yaml
  label: WAJ Blog API
  slug: waj-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-api-openapi.yml
- filename: waj-ai-blog-markdown-api-openapi.yml
  format: yaml
  label: WAJ Blog Markdown API
  slug: waj-ai-blog-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-markdown-api-openapi.yml
- filename: waj-ai-blog-search-api-openapi.yml
  format: yaml
  label: WAJ Blog Search API
  slug: waj-ai-blog-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-search-api-openapi.yml
- filename: waj-ai-docs-markdown-api-openapi.yml
  format: yaml
  label: WAJ Docs Markdown API
  slug: waj-ai-docs-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-markdown-api-openapi.yml
- filename: waj-ai-docs-search-api-openapi.yml
  format: yaml
  label: WAJ Docs Search API
  slug: waj-ai-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-search-api-openapi.yml
- filename: waj-ai-docs-sidebar-api-openapi.yml
  format: yaml
  label: WAJ Docs Sidebar API
  slug: waj-ai-docs-sidebar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-sidebar-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WAJ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
operation_count: 7
overview: 'WAJ exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WAJ
provider_slug: waj-ai
slug: waj-ai-agentic-access
source_filename: waj-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/waj-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/docs-search\n  method: get\n  operationId: searchDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs-sidebar\n  method: get\n  operationId: listDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs-markdown/{path}\n  method: get\n\
  \  operationId: getDocMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog-search\n  method: post\n  operationId: searchBlog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog/{slug}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog-markdown/{slug}\n  method: get\n  operationId: getBlogMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a\n  method: post\n  operationId: a2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/waj-ai/agentic-access/waj-ai-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Salon
- Booking
- Point-of-Sale
- Business Management
- MCP
- A2A
- Healthcare
- Middle East
---
