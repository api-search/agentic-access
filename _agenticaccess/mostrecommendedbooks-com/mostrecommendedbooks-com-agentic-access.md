---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: mostrecommendedbooks-com-books-api-openapi.yml
  format: yaml
  label: Most Recommended Books Books API
  slug: mostrecommendedbooks-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostrecommendedbooks-com/openapi/mostrecommendedbooks-com-books-api-openapi.yml
- filename: mostrecommendedbooks-com-lists-api-openapi.yml
  format: yaml
  label: Most Recommended Books Lists API
  slug: mostrecommendedbooks-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostrecommendedbooks-com/openapi/mostrecommendedbooks-com-lists-api-openapi.yml
- filename: mostrecommendedbooks-com-people-api-openapi.yml
  format: yaml
  label: Most Recommended Books People API
  slug: mostrecommendedbooks-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostrecommendedbooks-com/openapi/mostrecommendedbooks-com-people-api-openapi.yml
- filename: mostrecommendedbooks-com-series-api-openapi.yml
  format: yaml
  label: Most Recommended Books Series API
  slug: mostrecommendedbooks-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostrecommendedbooks-com/openapi/mostrecommendedbooks-com-series-api-openapi.yml
- filename: mostrecommendedbooks-com-summaries-api-openapi.yml
  format: yaml
  label: Most Recommended Books Summaries API
  slug: mostrecommendedbooks-com-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mostrecommendedbooks-com/openapi/mostrecommendedbooks-com-summaries-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Most Recommended Books Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Most Recommended Books exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Most Recommended Books
provider_slug: mostrecommendedbooks-com
slug: mostrecommendedbooks-com-agentic-access
source_filename: mostrecommendedbooks-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mostrecommendedbooks-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people/{slug}\n  method: get\n  operationId: getPersonRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/books/recommenders\n  method:\
  \ get\n  operationId: getBookRecommenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series/{slug}\n  method: get\n  operationId: getSeriesReadingOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lists/{slug}\n  method: get\n  operationId: getList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/summaries/{slug}\n  method: get\n  operationId: getSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mostrecommendedbooks-com/agentic-access/mostrecommendedbooks-com-agentic-access.yml
summary_line: 7 operations
tags:
- Book
- Recommendations
- Reading Lists
- Summary
- Literature
- Company
---
