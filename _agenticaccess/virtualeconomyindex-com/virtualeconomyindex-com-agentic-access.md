---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: virtualeconomyindex-com-games-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Games API
  slug: virtualeconomyindex-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-games-api-openapi.yml
- filename: virtualeconomyindex-com-indexes-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Indexes API
  slug: virtualeconomyindex-com-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-indexes-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Virtual Economy Index Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Virtual Economy Index exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Virtual Economy Index
provider_slug: virtualeconomyindex-com
slug: virtualeconomyindex-com-agentic-access
source_filename: virtualeconomyindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/virtualeconomyindex-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /games\n  method: get\n  operationId: getGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{game}/prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{game}/items\n  method: get\n  operationId: getItems\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{game}/items/{item}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/{game}/items/{item}/variants/{variant}/history\n  method: get\n  operationId: getItemHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexes\n  method: get\n  operationId: getIndexes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexes/{index}\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /indexes/{index}/values\n  method: get\n  operationId: getIndexValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indexes/{index}/history.csv\n  method: get\n  operationId: getIndexFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/virtualeconomyindex-com/agentic-access/virtualeconomyindex-com-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Gaming
- Prices
- Market Data
- Index
- Virtual Goods
- Counter-Strike 2
- Open Data
---
