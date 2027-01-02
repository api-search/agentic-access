---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: pewesenergy-com-catalogue-api-openapi.yml
  format: yaml
  label: PEWES ENERGY Catalogue API
  slug: pewesenergy-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pewesenergy-com/openapi/pewesenergy-com-catalogue-api-openapi.yml
- filename: pewesenergy-com-reseller-api-openapi.yml
  format: yaml
  label: PEWES ENERGY Reseller API
  slug: pewesenergy-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pewesenergy-com/openapi/pewesenergy-com-reseller-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PEWES ENERGY Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/reseller/v1/orders
operation_count: 6
overview: 'PEWES ENERGY exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PEWES ENERGY
provider_slug: pewesenergy-com
slug: pewesenergy-com-agentic-access
source_filename: pewesenergy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pewesenergy-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/catalog\n  method: get\n  operationId: listDrinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/v1/me\n  method: get\n  operationId: getReseller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/v1/products\n\
  \  method: get\n  operationId: listResellerProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/v1/orders\n  method: get\n  operationId: listResellerOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/v1/orders\n  method: post\n  operationId: createResellerOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reseller/v1/orders/{id}\n  method: get\n  operationId: getResellerOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pewesenergy-com/agentic-access/pewesenergy-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Energy Drinks
- Consumer Brand
- E-Commerce
- Subscription
- Beverages
---
