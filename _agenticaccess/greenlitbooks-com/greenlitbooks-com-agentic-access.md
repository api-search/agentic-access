---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: greenlitbooks-com-books-api-openapi.yml
  format: yaml
  label: Greenlit Books Books API
  slug: greenlitbooks-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-books-api-openapi.yml
- filename: greenlitbooks-com-catalog-api-openapi.yml
  format: yaml
  label: Greenlit Books Catalog API
  slug: greenlitbooks-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-catalog-api-openapi.yml
- filename: greenlitbooks-com-cite-api-openapi.yml
  format: yaml
  label: Greenlit Books Cite API
  slug: greenlitbooks-com-cite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-cite-api-openapi.yml
- filename: greenlitbooks-com-claims-api-openapi.yml
  format: yaml
  label: Greenlit Books Claims API
  slug: greenlitbooks-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-claims-api-openapi.yml
- filename: greenlitbooks-com-concepts-api-openapi.yml
  format: yaml
  label: Greenlit Books Concepts API
  slug: greenlitbooks-com-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-concepts-api-openapi.yml
- filename: greenlitbooks-com-greenlit-books-api-api-openapi.yml
  format: yaml
  label: Greenlit Books Greenlit Books API
  slug: greenlitbooks-com-greenlit-books-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-greenlit-books-api-api-openapi.yml
- filename: greenlitbooks-com-pages-api-openapi.yml
  format: yaml
  label: Greenlit Books Pages API
  slug: greenlitbooks-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-pages-api-openapi.yml
- filename: greenlitbooks-com-search-api-openapi.yml
  format: yaml
  label: Greenlit Books Search API
  slug: greenlitbooks-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-search-api-openapi.yml
- filename: greenlitbooks-com-series-api-openapi.yml
  format: yaml
  label: Greenlit Books Series API
  slug: greenlitbooks-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-series-api-openapi.yml
- filename: greenlitbooks-com-terms-api-openapi.yml
  format: yaml
  label: Greenlit Books Terms API
  slug: greenlitbooks-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-terms-api-openapi.yml
- filename: greenlitbooks-com-topics-api-openapi.yml
  format: yaml
  label: Greenlit Books Topics API
  slug: greenlitbooks-com-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenlitbooks-com/openapi/greenlitbooks-com-topics-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Greenlit Books Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Greenlit Books exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Greenlit Books
provider_slug: greenlitbooks-com
slug: greenlitbooks-com-agentic-access
source_filename: greenlitbooks-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/greenlitbooks-com-openapi-gpt.json, openapi/greenlitbooks-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /pages\n  method: get\n  operationId: searchPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages/doc\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId:\
  \ searchBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{slug}\n  method: get\n  operationId: getBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/search\n  method: get\n  operationId: searchClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cite\n  method: get\n  operationId: citeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books\n  method:\
  \ get\n  operationId: listBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{slug}\n  method: get\n  operationId: getBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /series\n  method: get\n  operationId: listSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /series/{slug}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /concepts\n  method: get\n  operationId: listConcepts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /claims\n  method: get\n  operationId: listClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/search\n  method: get\n  operationId: searchClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cite\n  method: get\n  operationId: citeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: listTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms/{slug}\n  method: get\n  operationId: getTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages\n  method: get\n  operationId: searchPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pages/doc\n  method: get\n  operationId: getPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/greenlitbooks-com/agentic-access/greenlitbooks-com-agentic-access.yml
summary_line: 22 operations
tags:
- Publishing
- Artificial Intelligence
- Books
- Technical
- Education
- Company
---
