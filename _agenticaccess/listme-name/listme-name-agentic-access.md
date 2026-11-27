---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: listme-name-catalog-api-openapi.yml
  format: yaml
  label: listme.name Catalog API
  slug: listme-name-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listme-name/openapi/listme-name-catalog-api-openapi.yml
- filename: listme-name-discovery-api-openapi.yml
  format: yaml
  label: listme.name Discovery API
  slug: listme-name-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listme-name/openapi/listme-name-discovery-api-openapi.yml
- filename: listme-name-learning-center-api-openapi.yml
  format: yaml
  label: listme.name Learning Center API
  slug: listme-name-learning-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listme-name/openapi/listme-name-learning-center-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: listme.name Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'listme.name exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: listme.name
provider_slug: listme-name
slug: listme-name-agentic-access
source_filename: listme-name-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/listme-name-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search.json\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories.json\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}.json\n  method: get\n  operationId: getCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}.json\n  method: get\n  operationId: getRanking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products.json\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}.json\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /alternatives/{slug}.json\n  method: get\n  operationId: getAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare.json\n  method: get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learn.json\n  method: get\n  operationId: listLessons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /learn/{slug}.json\n  method: get\n  operationId: getLesson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/{key}.json\n  method: get\n  operationId: getComparison\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/products.csv\n  method: get\n  operationId: exportProductsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/products.ndjson\n  method: get\n  operationId: exportProductsNdjson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/listme-name/agentic-access/listme-name-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Software
- Rankings
- Comparison
- Learning
---
