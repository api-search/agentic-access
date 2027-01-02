---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: esdeveniments-cat-events-api-openapi.yml
  format: yaml
  label: Esdeveniments.cat Events API
  slug: esdeveniments-cat-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esdeveniments-cat/openapi/esdeveniments-cat-events-api-openapi.yml
- filename: esdeveniments-cat-news-api-openapi.yml
  format: yaml
  label: Esdeveniments.cat News API
  slug: esdeveniments-cat-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esdeveniments-cat/openapi/esdeveniments-cat-news-api-openapi.yml
- filename: esdeveniments-cat-reference-api-openapi.yml
  format: yaml
  label: Esdeveniments.cat Reference API
  slug: esdeveniments-cat-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esdeveniments-cat/openapi/esdeveniments-cat-reference-api-openapi.yml
- filename: esdeveniments-cat-sponsors-api-openapi.yml
  format: yaml
  label: Esdeveniments.cat Sponsors API
  slug: esdeveniments-cat-sponsors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esdeveniments-cat/openapi/esdeveniments-cat-sponsors-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Esdeveniments.cat Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/sponsors/checkout
operation_count: 10
overview: 'Esdeveniments.cat exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Esdeveniments.cat
provider_slug: esdeveniments-cat
slug: esdeveniments-cat-agentic-access
source_filename: esdeveniments-cat-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/esdeveniments-cat-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/news\n  method: get\n  operationId:\
  \ listNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/news/{slug}\n  method: get\n  operationId: getNewsArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places\n  method: get\n  operationId: listPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{slug}\n  method: get\n  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/regions\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sponsors/checkout\n  method: post\n  operationId: createSponsorCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/esdeveniments-cat/agentic-access/esdeveniments-cat-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Events
- Platform
- Catalonia
- Cultural
- Community
---
