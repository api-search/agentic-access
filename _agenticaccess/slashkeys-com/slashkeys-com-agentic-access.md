---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: slashkeys-com-all-time-lows-api-openapi.yml
  format: yaml
  label: SlashKeys All Time Lows API
  slug: slashkeys-com-all-time-lows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-all-time-lows-api-openapi.yml
- filename: slashkeys-com-deals-api-openapi.yml
  format: yaml
  label: SlashKeys Deals API
  slug: slashkeys-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-deals-api-openapi.yml
- filename: slashkeys-com-free-games-api-openapi.yml
  format: yaml
  label: SlashKeys Free Games API
  slug: slashkeys-com-free-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-free-games-api-openapi.yml
- filename: slashkeys-com-games-api-openapi.yml
  format: yaml
  label: SlashKeys Games API
  slug: slashkeys-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-games-api-openapi.yml
- filename: slashkeys-com-search-api-openapi.yml
  format: yaml
  label: SlashKeys Search API
  slug: slashkeys-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashkeys-com/openapi/slashkeys-com-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SlashKeys Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'SlashKeys exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SlashKeys
provider_slug: slashkeys-com
slug: slashkeys-com-agentic-access
source_filename: slashkeys-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/slashkeys-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /deals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /all-time-lows\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /free-games\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slashkeys-com/agentic-access/slashkeys-com-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Gaming
- Price Comparison
- Digital Keys
---
