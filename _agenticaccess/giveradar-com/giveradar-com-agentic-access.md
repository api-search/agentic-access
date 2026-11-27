---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: giveradar-com-charities-api-openapi.yml
  format: yaml
  label: GiveRadar Charities API
  slug: giveradar-com-charities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giveradar-com/openapi/giveradar-com-charities-api-openapi.yml
- filename: giveradar-com-platform-api-openapi.yml
  format: yaml
  label: GiveRadar Platform API
  slug: giveradar-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giveradar-com/openapi/giveradar-com-platform-api-openapi.yml
- filename: giveradar-com-reviews-api-openapi.yml
  format: yaml
  label: GiveRadar Reviews API
  slug: giveradar-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giveradar-com/openapi/giveradar-com-reviews-api-openapi.yml
- filename: giveradar-com-search-api-openapi.yml
  format: yaml
  label: GiveRadar Search API
  slug: giveradar-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giveradar-com/openapi/giveradar-com-search-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GiveRadar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'GiveRadar exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GiveRadar
provider_slug: giveradar-com
slug: giveradar-com-agentic-access
source_filename: giveradar-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/giveradar-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /search/\n  method: get\n  operationId: searchCharities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charity/{slug}/\n  method: get\n  operationId: getCharity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charity/{slug}/financials/\n  method:\
  \ get\n  operationId: getCharityFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charity/{slug}/news/\n  method: get\n  operationId: getCharityNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charity/{slug}/reviews/\n  method: post\n  operationId: createReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats/\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/giveradar-com/agentic-access/giveradar-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Charity
- Data
- Non-Profit
- Global
---
