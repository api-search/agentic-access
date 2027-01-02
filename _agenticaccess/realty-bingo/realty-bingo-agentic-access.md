---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: realty-bingo-alerts-api-openapi.yml
  format: yaml
  label: Realty.Bingo Alerts API
  slug: realty-bingo-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-alerts-api-openapi.yml
- filename: realty-bingo-brief-api-openapi.yml
  format: yaml
  label: Realty.Bingo Brief API
  slug: realty-bingo-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-brief-api-openapi.yml
- filename: realty-bingo-history-api-openapi.yml
  format: yaml
  label: Realty.Bingo History API
  slug: realty-bingo-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-history-api-openapi.yml
- filename: realty-bingo-property-api-openapi.yml
  format: yaml
  label: Realty.Bingo Property API
  slug: realty-bingo-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-property-api-openapi.yml
- filename: realty-bingo-search-api-openapi.yml
  format: yaml
  label: Realty.Bingo Search API
  slug: realty-bingo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-search-api-openapi.yml
- filename: realty-bingo-watchlists-api-openapi.yml
  format: yaml
  label: Realty.Bingo Watchlists API
  slug: realty-bingo-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realty-bingo/openapi/realty-bingo-watchlists-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Realty.Bingo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Realty.Bingo exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Realty.Bingo
provider_slug: realty-bingo
slug: realty-bingo-agentic-access
source_filename: realty-bingo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/realty-bingo-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchHomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alerts\n  method: get\n  operationId: getAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /property\n  method: get\n  operationId: getProperty\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: getPropertyHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists\n  method: get\n  operationId: listWatchlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/realty-bingo/agentic-access/realty-bingo-agentic-access.yml
summary_line: 6 operations
tags:
- Real Estate
- Artificial Intelligence
- Notification
- Home Search
- Property Alerts
---
