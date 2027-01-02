---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: thegtmdirectory-com-categories-api-openapi.yml
  format: yaml
  label: The GTM Directory Categories API
  slug: thegtmdirectory-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-categories-api-openapi.yml
- filename: thegtmdirectory-com-prices-api-openapi.yml
  format: yaml
  label: The GTM Directory Prices API
  slug: thegtmdirectory-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-prices-api-openapi.yml
- filename: thegtmdirectory-com-stats-api-openapi.yml
  format: yaml
  label: The GTM Directory Stats API
  slug: thegtmdirectory-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-stats-api-openapi.yml
- filename: thegtmdirectory-com-tools-api-openapi.yml
  format: yaml
  label: The GTM Directory Tools API
  slug: thegtmdirectory-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegtmdirectory-com/openapi/thegtmdirectory-com-tools-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The GTM Directory Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'The GTM Directory exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The GTM Directory
provider_slug: thegtmdirectory-com
slug: thegtmdirectory-com-agentic-access
source_filename: thegtmdirectory-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thegtmdirectory-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tools\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}/card\n  method: get\n  operationId:\
  \ getToolCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{slug}/prices\n  method: get\n  operationId: getToolPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thegtmdirectory-com/agentic-access/thegtmdirectory-com-agentic-access.yml
summary_line: 7 operations
tags:
- Directory
- GTM-Tools
- Pricing Data
- MCP
- Sales Enablement
---
