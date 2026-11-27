---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: test-well-com-catalog-api-openapi.yml
  format: yaml
  label: TestWell Catalog API
  slug: test-well-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-catalog-api-openapi.yml
- filename: test-well-com-catalog-json-api-openapi.yml
  format: yaml
  label: TestWell Catalog.json API
  slug: test-well-com-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-catalog-json-api-openapi.yml
- filename: test-well-com-checkout-api-openapi.yml
  format: yaml
  label: TestWell Checkout API
  slug: test-well-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-checkout-api-openapi.yml
- filename: test-well-com-compare-api-openapi.yml
  format: yaml
  label: TestWell Compare API
  slug: test-well-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-compare-api-openapi.yml
- filename: test-well-com-content-api-openapi.yml
  format: yaml
  label: TestWell Content API
  slug: test-well-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-content-api-openapi.yml
- filename: test-well-com-locations-api-openapi.yml
  format: yaml
  label: TestWell Locations API
  slug: test-well-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-locations-api-openapi.yml
- filename: test-well-com-quote-api-openapi.yml
  format: yaml
  label: TestWell Quote API
  slug: test-well-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-quote-api-openapi.yml
- filename: test-well-com-reference-api-openapi.yml
  format: yaml
  label: TestWell Reference API
  slug: test-well-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-reference-api-openapi.yml
- filename: test-well-com-reference-ranges-json-api-openapi.yml
  format: yaml
  label: TestWell Reference Ranges.json API
  slug: test-well-com-reference-ranges-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/test-well-com/openapi/test-well-com-reference-ranges-json-api-openapi.yml
consequence_counts:
  physical: 6
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TestWell Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/cancel_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/complete_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/create_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/get_checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/quote_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/update_checkout
operation_count: 21
overview: 'TestWell exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TestWell
provider_slug: test-well-com
slug: test-well-com-agentic-access
source_filename: test-well-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/test-well-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 10\n    acting: 11\n  by_consequence:\n    read: 10\n    write: 5\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/catalog.json\n  method: get\n  operationId: listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/{slug}\n  method: get\n  operationId: getCatalogItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference-ranges.json\n\
  \  method: get\n  operationId: listReferenceRanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/search_tests\n  method: post\n  operationId: search_tests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/get_test\n  method: post\n  operationId: get_test\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/list_panels\n  method: post\n  operationId: list_panels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/recommend_tests\n  method: post\n  operationId: recommend_tests\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/quote_order\n  method: post\n  operationId: quote_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/create_checkout\n  method: post\n  operationId: create_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/agent/update_checkout\n  method: post\n  operationId: update_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/get_checkout\n  method: post\n  operationId: get_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/cancel_checkout\n  method: post\n  operationId: cancel_checkout\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/complete_checkout\n  method: post\n  operationId: complete_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/find_draw_sites\n  method: post\n  operationId: find_draw_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/lookup_reference_range\n  method: post\n  operationId:\
  \ lookup_reference_range\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/compare_prices\n  method: post\n  operationId: compare_prices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/interpret_results\n  method: post\n  operationId: interpret_results\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/convert_units\n  method: post\n  operationId: convert_units\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/calculate_free_testosterone\n  method: post\n  operationId: calculate_free_testosterone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/compare_provider\n  method: post\n  operationId: compare_provider\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/get_guide\n  method: post\n  operationId: get_guide\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/test-well-com/agentic-access/test-well-com-agentic-access.yml
summary_line: 21 operations · 11 acting
tags:
- Medical
- Direct-to-Consumer
- LabTesting
- Healthcare
- US
---
