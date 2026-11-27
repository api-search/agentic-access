---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: carathunter-com-public-api-openapi.yml
  format: yaml
  label: Carat Hunter Public API
  slug: carathunter-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carathunter-com/openapi/carathunter-com-public-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Carat Hunter Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Carat Hunter exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Carat Hunter
provider_slug: carathunter-com
slug: carathunter-com-agentic-access
source_filename: carathunter-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/carathunter-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 1\n    connected: 6\n  by_consequence:\n    write: 1\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /public/cite\n  method: post\n  operationId: citePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/glossary/{term}\n  method: get\n  operationId: getGlossaryTerm\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market-pulse/weekly/{yw}\n  method: get\n  operationId: getWeeklyMarketPulse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/showcase-comparisons\n  method: get\n  operationId: getShowcaseComparisons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/diamond/{id}\n  method: get\n  operationId: getPublicDiamond\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/price/{slug}\n  method: get\n  operationId: getPriceAggregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /public/cited-by\n  method: get\n  operationId: getCitedBy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/carathunter-com/agentic-access/carathunter-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Diamonds
- Jewelry
- Price Comparison
- Retail
- E-Commerce
- Market Data
- Artificial Intelligence
---
