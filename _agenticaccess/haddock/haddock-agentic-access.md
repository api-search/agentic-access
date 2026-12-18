---
acting_count: 2
action_class_counts:
  acting: 2
api_specs:
- filename: haddock-catalog-api-openapi.yml
  format: yaml
  label: haddock Catalog API
  slug: haddock-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-catalog-api-openapi.yml
- filename: haddock-orders-api-openapi.yml
  format: yaml
  label: haddock Orders API
  slug: haddock-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-orders-api-openapi.yml
consequence_counts:
  physical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: haddock Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/
operation_count: 2
overview: 'haddock exposes 2 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: haddock
provider_slug: haddock
slug: haddock-agentic-access
source_filename: haddock-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/haddock-pos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 2\n  by_consequence:\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /catalog/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/haddock/agentic-access/haddock-agentic-access.yml
summary_line: 2 operations · 2 acting
tags:
- Company
- Restaurants
- Hospitality
- Artificial Intelligence
- Restaurant Management
- Accounting
- Procurement
- Inventory
---
