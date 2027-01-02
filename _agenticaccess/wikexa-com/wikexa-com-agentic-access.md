---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: wikexa-com-article-api-openapi.yml
  format: yaml
  label: Wikexa Article API
  slug: wikexa-com-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-article-api-openapi.yml
- filename: wikexa-com-define-api-openapi.yml
  format: yaml
  label: Wikexa Define API
  slug: wikexa-com-define-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-define-api-openapi.yml
- filename: wikexa-com-lookup-api-openapi.yml
  format: yaml
  label: Wikexa Lookup API
  slug: wikexa-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-lookup-api-openapi.yml
- filename: wikexa-com-mcp-api-openapi.yml
  format: yaml
  label: Wikexa MCP API
  slug: wikexa-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-mcp-api-openapi.yml
- filename: wikexa-com-papers-api-openapi.yml
  format: yaml
  label: Wikexa Papers API
  slug: wikexa-com-papers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-papers-api-openapi.yml
- filename: wikexa-com-recent-api-openapi.yml
  format: yaml
  label: Wikexa Recent API
  slug: wikexa-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-recent-api-openapi.yml
- filename: wikexa-com-search-api-openapi.yml
  format: yaml
  label: Wikexa Search API
  slug: wikexa-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-search-api-openapi.yml
- filename: wikexa-com-stats-api-openapi.yml
  format: yaml
  label: Wikexa Stats API
  slug: wikexa-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikexa-com/openapi/wikexa-com-stats-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Wikexa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Wikexa exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wikexa
provider_slug: wikexa-com
slug: wikexa-com-agentic-access
source_filename: wikexa-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wikxref-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/lookup\n  method: get\n  operationId: lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/article\n  method: get\n  operationId: article\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/define\n  method: get\n  operationId: define\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recent\n  method: get\n  operationId: recent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/papers\n  method: get\n  operationId: papers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wikexa-com/agentic-access/wikexa-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Knowledge API
- AI Agents
- Structured Data
- Free Tier
- Open Data
---
