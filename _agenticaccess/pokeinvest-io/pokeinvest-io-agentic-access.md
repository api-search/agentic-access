---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 15
api_specs:
- filename: pokeinvest-io-cards-api-openapi.yml
  format: yaml
  label: PokeInvest Cards API
  slug: pokeinvest-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-cards-api-openapi.yml
- filename: pokeinvest-io-files-api-openapi.yml
  format: yaml
  label: PokeInvest Files API
  slug: pokeinvest-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-files-api-openapi.yml
- filename: pokeinvest-io-keys-api-openapi.yml
  format: yaml
  label: PokeInvest Keys API
  slug: pokeinvest-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-keys-api-openapi.yml
- filename: pokeinvest-io-scanner-api-openapi.yml
  format: yaml
  label: PokeInvest Scanner API
  slug: pokeinvest-io-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-scanner-api-openapi.yml
- filename: pokeinvest-io-search-api-openapi.yml
  format: yaml
  label: PokeInvest Search API
  slug: pokeinvest-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-search-api-openapi.yml
- filename: pokeinvest-io-sets-api-openapi.yml
  format: yaml
  label: PokeInvest Sets API
  slug: pokeinvest-io-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokeinvest-io/openapi/pokeinvest-io-sets-api-openapi.yml
consequence_counts:
  read: 15
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PokeInvest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'PokeInvest exposes 16 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PokeInvest
provider_slug: pokeinvest-io
slug: pokeinvest-io-agentic-access
source_filename: pokeinvest-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pokeinvest-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 1\n    connected: 15\n  by_consequence:\n    write: 1\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/identify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/population-history/{card}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/population/{card}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/price\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/price-history/{card}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/prices/{card}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sales/{card}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/set-index/{set}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/set-prices/{set}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/grade-prices-export.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pop-export.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices-export.csv\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sales-export.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sealed-export.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/free\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pokeinvest-io/agentic-access/pokeinvest-io-agentic-access.yml
summary_line: 16 operations · 1 acting
tags:
- Company
- Pokemon
- Trading Cards
- Collectibles
- Pricing Data
- Card Grading
- Market Data
- MCP
---
