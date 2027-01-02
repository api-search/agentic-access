---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: builtbyme-io-categories-api-openapi.yml
  format: yaml
  label: BuiltByMe Categories API
  slug: builtbyme-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-categories-api-openapi.yml
- filename: builtbyme-io-discovery-api-openapi.yml
  format: yaml
  label: BuiltByMe Discovery API
  slug: builtbyme-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-discovery-api-openapi.yml
- filename: builtbyme-io-leaderboard-api-openapi.yml
  format: yaml
  label: BuiltByMe Leaderboard API
  slug: builtbyme-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-leaderboard-api-openapi.yml
- filename: builtbyme-io-makers-api-openapi.yml
  format: yaml
  label: BuiltByMe Makers API
  slug: builtbyme-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-makers-api-openapi.yml
- filename: builtbyme-io-products-api-openapi.yml
  format: yaml
  label: BuiltByMe Products API
  slug: builtbyme-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/builtbyme-io/openapi/builtbyme-io-products-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BuiltByMe Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'BuiltByMe exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BuiltByMe
provider_slug: builtbyme-io
slug: builtbyme-io-agentic-access
source_filename: builtbyme-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/builtbyme-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{slug}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/makers/{username}\n  method: get\n  operationId: getMaker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/builtbyme-io/agentic-access/builtbyme-io-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Product Directory
- Indie Makers
- Startups
- Leaderboards
- MCP
- Public APIs
- Read Only
---
