---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: askgina-ai-archive-json-api-openapi.yml
  format: yaml
  label: Ask Gina Archive.json API
  slug: askgina-ai-archive-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-archive-json-api-openapi.yml
- filename: askgina-ai-data-hot-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data Hot.json API
  slug: askgina-ai-data-hot-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-hot-json-api-openapi.yml
- filename: askgina-ai-data-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data.json API
  slug: askgina-ai-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-json-api-openapi.yml
- filename: askgina-ai-search-api-openapi.yml
  format: yaml
  label: Ask Gina Search API
  slug: askgina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-search-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ask Gina Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Ask Gina exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ask Gina
provider_slug: askgina-ai
slug: askgina-ai-agentic-access
source_filename: askgina-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/askgina-ai-cyber-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search\n  method: get\n  operationId: searchIncidentsByMeaning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data.json\n  method: get\n  operationId: getLiveSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-hot.json\n  method: get\n  operationId: getHotSnapshot\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive.json\n  method: get\n  operationId: getArchiveSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/askgina-ai/agentic-access/askgina-ai-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Cryptocurrency
- Trading
- Prediction Markets
- AI Agents
- MCP
- Finance
- Cybersecurity
- DeFi
---
