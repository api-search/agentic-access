---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: aivisibilitycensus-com-engine-link-stats-api-openapi.yml
  format: yaml
  label: AI Visibility Census Engine Link Stats API
  slug: aivisibilitycensus-com-engine-link-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-engine-link-stats-api-openapi.yml
- filename: aivisibilitycensus-com-lists-api-openapi.yml
  format: yaml
  label: AI Visibility Census Lists API
  slug: aivisibilitycensus-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-lists-api-openapi.yml
- filename: aivisibilitycensus-com-meta-api-openapi.yml
  format: yaml
  label: AI Visibility Census Meta API
  slug: aivisibilitycensus-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-meta-api-openapi.yml
- filename: aivisibilitycensus-com-brands-api-openapi.yml
  format: yaml
  label: AI Visibility Census Brands API
  slug: aivisibilitycensus-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-brands-api-openapi.yml
- filename: aivisibilitycensus-com-crawl-statistics-api-openapi.yml
  format: yaml
  label: AI Visibility Census Crawl Statistics API
  slug: aivisibilitycensus-com-crawl-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-crawl-statistics-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AI Visibility Census Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'AI Visibility Census exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI Visibility Census
provider_slug: aivisibilitycensus-com
slug: aivisibilitycensus-com-agentic-access
source_filename: aivisibilitycensus-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/aivisibilitycensus-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists\n  method: get\n  operationId: listLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lists/{id}\n  method: get\n  operationId: getList\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brands\n  method: get\n  operationId: searchBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brands/{slug}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engine-link-stats\n  method: get\n  operationId: getEngineLinkStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl-statistics\n  method: get\n  operationId: getCrawlStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/aivisibilitycensus-com/agentic-access/aivisibilitycensus-com-agentic-access.yml
summary_line: 7 operations
tags:
- Artificial Intelligence
- Data
- Visibility
- Census
- Open Data
- Ireland
---
