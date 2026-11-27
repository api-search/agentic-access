---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 12
api_specs:
- filename: fortitude21-com-adr-points-api-openapi.yml
  format: yaml
  label: Fortitude21 Adr Points API
  slug: fortitude21-com-adr-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-adr-points-api-openapi.yml
- filename: fortitude21-com-bund-size-api-openapi.yml
  format: yaml
  label: Fortitude21 Bund Size API
  slug: fortitude21-com-bund-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-bund-size-api-openapi.yml
- filename: fortitude21-com-categories-api-openapi.yml
  format: yaml
  label: Fortitude21 Categories API
  slug: fortitude21-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-categories-api-openapi.yml
- filename: fortitude21-com-ibc-dates-api-openapi.yml
  format: yaml
  label: Fortitude21 Ibc Dates API
  slug: fortitude21-com-ibc-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-ibc-dates-api-openapi.yml
- filename: fortitude21-com-jerry-cans-api-openapi.yml
  format: yaml
  label: Fortitude21 Jerry Cans API
  slug: fortitude21-com-jerry-cans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-jerry-cans-api-openapi.yml
- filename: fortitude21-com-products-api-openapi.yml
  format: yaml
  label: Fortitude21 Products API
  slug: fortitude21-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-products-api-openapi.yml
- filename: fortitude21-com-rfq-api-openapi.yml
  format: yaml
  label: Fortitude21 Rfq API
  slug: fortitude21-com-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-rfq-api-openapi.yml
- filename: fortitude21-com-un-decode-api-openapi.yml
  format: yaml
  label: Fortitude21 Un Decode API
  slug: fortitude21-com-un-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-un-decode-api-openapi.yml
- filename: fortitude21-com-un-packaging-api-openapi.yml
  format: yaml
  label: Fortitude21 Un Packaging API
  slug: fortitude21-com-un-packaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-un-packaging-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fortitude21 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/rfq
operation_count: 19
overview: 'Fortitude21 exposes 19 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fortitude21
provider_slug: fortitude21-com
slug: fortitude21-com-agentic-access
source_filename: fortitude21-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/fortitude21-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 12\n    acting: 7\n  by_consequence:\n    read: 12\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/un-packaging\n  method: get\n  operationId: unNumberPackaging\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/un-packaging\n  method: post\n  operationId: unNumberPackagingPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/un-decode\n  method: get\n  operationId: decodeUnMark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/un-decode\n  method: post\n  operationId: decodeUnMarkPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ibc-dates\n  method: get\n  operationId: ibcInspectionDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ibc-dates\n  method: post\n  operationId: ibcInspectionDatesPost\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/adr-points\n  method: get\n  operationId: adr1000Points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/adr-points\n  method: post\n  operationId: adr1000PointsPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bund-size\n  method: get\n  operationId: bundSize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/bund-size\n  method: post\n  operationId: bundSizePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jerry-cans\n  method: get\n  operationId: jerryCanQuantity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jerry-cans\n  method: post\n  operationId: jerryCanQuantityPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products\n  method: get\n \
  \ operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/compare\n  method: get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}/pricing\n  method: get\n  operationId: getProductPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}/documents\n  method: get\n  operationId: getProductDocuments\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: getProductCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfq\n  method: post\n  operationId: createQuoteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fortitude21-com/agentic-access/fortitude21-com-agentic-access.yml
summary_line: 19 operations · 7 acting
tags:
- Manufacturing
- Wholesale
- Containers
- OEM
- Singapore
---
