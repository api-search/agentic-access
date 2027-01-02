---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: synspective-archive-order-api-openapi.yml
  format: yaml
  label: Synspective Archive Order API
  slug: synspective-archive-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-archive-order-api-openapi.yml
- filename: synspective-catalog-api-openapi.yml
  format: yaml
  label: Synspective Catalog API
  slug: synspective-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-catalog-api-openapi.yml
- filename: synspective-order-api-openapi.yml
  format: yaml
  label: Synspective Order API
  slug: synspective-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-order-api-openapi.yml
- filename: synspective-product-data-api-openapi.yml
  format: yaml
  label: Synspective Product Data API
  slug: synspective-product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-product-data-api-openapi.yml
- filename: synspective-tasking-api-openapi.yml
  format: yaml
  label: Synspective Tasking API
  slug: synspective-tasking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synspective/openapi/synspective-tasking-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Synspective Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /archive-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /archive-order/review
operation_count: 16
overview: 'Synspective exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Synspective
provider_slug: synspective
slug: synspective-agentic-access
source_filename: synspective-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/synspective-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 4\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /tasking/candidate/search\n  method: post\n  operationId: TaskingController_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasking/candidate/collection\n  method: post\n  operationId: TaskingController_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /tasking\n  method: post\n  operationId: TaskingController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasking/request\n  method: post\n  operationId: TaskingController_createWithTaskingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasking/review\n  method: post\n  operationId: TaskingController_review\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasking/{id}/status\n  method: get\n  operationId: TaskingController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasking/{id}/status\n  method: patch\n  operationId: TaskingController_updateStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasking/{id}/products\n  method: get\n  operationId: TaskingController_getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasking/search\n  method: get\n\
  \  operationId: TaskingController_getMany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /product-data/search\n  method: post\n  operationId: PublicProductDataSearchController_getManyOrdered\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive-order\n  method: post\n  operationId: ArchiveOrderController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /archive-order/search\n  method: post\n  operationId: ArchiveOrderController_getManySearch\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive-order/{id}\n  method: get\n  operationId: ArchiveOrderController_getOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive-order/review\n  method: post\n  operationId: ArchiveOrderController_review\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/search\n  method: get\n  operationId: CatalogController_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /catalog/search\n  method: post\n  operationId: CatalogController_searchFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/synspective/agentic-access/synspective-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Company
- Satellite
- Earth Observation
- SAR
- Geospatial
- Remote Sensing
- Space
- Disaster Response
---
