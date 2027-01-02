---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: every-ai-com-agent-api-openapi.yml
  format: yaml
  label: EveryAI Agent API
  slug: every-ai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-agent-api-openapi.yml
- filename: every-ai-com-compare-api-openapi.yml
  format: yaml
  label: EveryAI Compare API
  slug: every-ai-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-compare-api-openapi.yml
- filename: every-ai-com-price-api-openapi.yml
  format: yaml
  label: EveryAI Price API
  slug: every-ai-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-price-api-openapi.yml
- filename: every-ai-com-recommend-api-openapi.yml
  format: yaml
  label: EveryAI Recommend API
  slug: every-ai-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-recommend-api-openapi.yml
- filename: every-ai-com-tools-api-openapi.yml
  format: yaml
  label: EveryAI Tools API
  slug: every-ai-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/every-ai-com/openapi/every-ai-com-tools-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EveryAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'EveryAI exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EveryAI
provider_slug: every-ai-com
slug: every-ai-com-agentic-access
source_filename: every-ai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/every-ai-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/recommend\n  method: get\n  operationId: recommendTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/compare\n  method: get\n  operationId: compareTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/get\n  method: get\n  operationId: getTool\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/submit\n  method: post\n  operationId: submitTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/check\n  method: get\n  operationId: checkListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/offer\n  method: get\n  operationId: getFeaturedOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/search\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/price\n  method: get\n  operationId: featuredPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/every-ai-com/agentic-access/every-ai-com-agentic-access.yml
summary_line: 8 operations
tags:
- AI Tools
- Directory
- Recommendations
- Agent-Native
- MCP
- A2A
- Agent Skills
- Search
- Company
---
