---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: growlet-io-benchmarks-api-openapi.yml
  format: yaml
  label: Growlet Benchmarks API
  slug: growlet-io-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-benchmarks-api-openapi.yml
- filename: growlet-io-ideas-api-openapi.yml
  format: yaml
  label: Growlet Ideas API
  slug: growlet-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-ideas-api-openapi.yml
- filename: growlet-io-startups-api-openapi.yml
  format: yaml
  label: Growlet Startups API
  slug: growlet-io-startups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-startups-api-openapi.yml
- filename: growlet-io-stats-api-openapi.yml
  format: yaml
  label: Growlet Stats API
  slug: growlet-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-stats-api-openapi.yml
- filename: growlet-io-verification-guide-api-openapi.yml
  format: yaml
  label: Growlet Verification Guide API
  slug: growlet-io-verification-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-verification-guide-api-openapi.yml
- filename: growlet-io-verified-api-openapi.yml
  format: yaml
  label: Growlet Verified API
  slug: growlet-io-verified-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growlet-io/openapi/growlet-io-verified-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Growlet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Growlet exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Growlet
provider_slug: growlet-io
slug: growlet-io-agentic-access
source_filename: growlet-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/growlet-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/startups\n  method: get\n  operationId: search_startups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verified\n  method: get\n  operationId: list_verified_startups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/benchmarks\n  method: get\n  operationId:\
  \ get_revenue_benchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: get_growlet_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ideas\n  method: get\n  operationId: list_startup_ideas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verification-guide\n  method: get\n  operationId: get_verification_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/startups/{slug}\n  method: get\n  operationId: get_startup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/growlet-io/agentic-access/growlet-io-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Startups
- Revenue Verification
- Investor
- Benchmarks
- MCP
- Open Data
---
