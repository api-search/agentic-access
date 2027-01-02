---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: prisjakten-no-grocery-api-openapi.yml
  format: yaml
  label: Prisjakten Grocery API
  slug: prisjakten-no-grocery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-grocery-api-openapi.yml
- filename: prisjakten-no-products-api-openapi.yml
  format: yaml
  label: Prisjakten Products API
  slug: prisjakten-no-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-products-api-openapi.yml
- filename: prisjakten-no-search-api-openapi.yml
  format: yaml
  label: Prisjakten Search API
  slug: prisjakten-no-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-search-api-openapi.yml
- filename: prisjakten-no-status-api-openapi.yml
  format: yaml
  label: Prisjakten Status API
  slug: prisjakten-no-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prisjakten-no/openapi/prisjakten-no-status-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prisjakten Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Prisjakten exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prisjakten
provider_slug: prisjakten-no
slug: prisjakten-no-agentic-access
source_filename: prisjakten-no-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/prisjakten-no-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/status\n  method: get\n  operationId: hentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: sokProdukter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{id}\n  method: get\n  operationId: hentProdukt\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grocery/products\n  method: get\n  operationId: hentDagligvarer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grocery/products/{slug}\n  method: get\n  operationId: hentDagligvare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/grocery/prices/recent\n  method: get\n  operationId: hentNyeDagligvarepriser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prisjakten-no/agentic-access/prisjakten-no-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Price Comparison
- Norwegian
- E-Commerce
- Consumer
---
