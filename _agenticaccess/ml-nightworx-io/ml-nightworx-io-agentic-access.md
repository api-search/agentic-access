---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: ml-nightworx-io-health-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Health API
  slug: ml-nightworx-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-health-api-openapi.yml
- filename: ml-nightworx-io-products-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Products API
  slug: ml-nightworx-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-products-api-openapi.yml
- filename: ml-nightworx-io-products-jsonld-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Products.jsonld API
  slug: ml-nightworx-io-products-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-products-jsonld-api-openapi.yml
- filename: ml-nightworx-io-retailers-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Retailers API
  slug: ml-nightworx-io-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-retailers-api-openapi.yml
- filename: ml-nightworx-io-search-api-openapi.yml
  format: yaml
  label: CUBBY HOUSE by ML-NIGHTWORX Search API
  slug: ml-nightworx-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ml-nightworx-io/openapi/ml-nightworx-io-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CUBBY HOUSE by ML-NIGHTWORX Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'CUBBY HOUSE by ML-NIGHTWORX exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CUBBY HOUSE by ML-NIGHTWORX
provider_slug: ml-nightworx-io
slug: ml-nightworx-io-agentic-access
source_filename: ml-nightworx-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ml-nightworx-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: searchMattresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/retailers\n  method: get\n  operationId: listRetailers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products.jsonld\n  method: get\n  operationId: getProductCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ml-nightworx-io/agentic-access/ml-nightworx-io-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Mattresses
- E-Commerce
- Product Comparison
- Artificial Intelligence
- AI Agents
- Retail
- Australia
- Sleep
---
