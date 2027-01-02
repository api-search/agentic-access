---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: polycoolapp-com-arbitrage-api-openapi.yml
  format: yaml
  label: Polycool Arbitrage API
  slug: polycoolapp-com-arbitrage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-arbitrage-api-openapi.yml
- filename: polycoolapp-com-brief-api-openapi.yml
  format: yaml
  label: Polycool Brief API
  slug: polycoolapp-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-brief-api-openapi.yml
- filename: polycoolapp-com-leaderboard-api-openapi.yml
  format: yaml
  label: Polycool Leaderboard API
  slug: polycoolapp-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-leaderboard-api-openapi.yml
- filename: polycoolapp-com-smart-money-api-openapi.yml
  format: yaml
  label: Polycool Smart Money API
  slug: polycoolapp-com-smart-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-smart-money-api-openapi.yml
- filename: polycoolapp-com-stats-api-openapi.yml
  format: yaml
  label: Polycool Stats API
  slug: polycoolapp-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-stats-api-openapi.yml
- filename: polycoolapp-com-top-traders-api-openapi.yml
  format: yaml
  label: Polycool Top Traders API
  slug: polycoolapp-com-top-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-top-traders-api-openapi.yml
- filename: polycoolapp-com-traders-api-openapi.yml
  format: yaml
  label: Polycool Traders API
  slug: polycoolapp-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-traders-api-openapi.yml
- filename: polycoolapp-com-whale-trades-api-openapi.yml
  format: yaml
  label: Polycool Whale Trades API
  slug: polycoolapp-com-whale-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polycoolapp-com/openapi/polycoolapp-com-whale-trades-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Polycool Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Polycool exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Polycool
provider_slug: polycoolapp-com
slug: polycoolapp-com-agentic-access
source_filename: polycoolapp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/polycloolapp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /traders\n  method: get\n  operationId: search_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traders/{trader}\n  method: get\n  operationId: get_trader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traders/batch\n  method: get\n  operationId: get_traders\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /top-traders\n  method: get\n  operationId: get_top_traders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboard\n  method: get\n  operationId: get_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /smart-money\n  method: get\n  operationId: get_smart_money\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whale-trades\n  method: get\n  operationId: get_whale_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /stats\n  method: get\n  operationId: get_polymarket_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arbitrage\n  method: get\n  operationId: get_arbitrage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: get\n  operationId: get_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/polycoolapp-com/agentic-access/polycoolapp-com-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Trading
- Mobile App
- Polymarket
---
