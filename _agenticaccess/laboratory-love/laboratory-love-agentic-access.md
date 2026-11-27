---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: laboratory-love-checkouts-api-openapi.yml
  format: yaml
  label: Laboratory Love Checkouts API
  slug: laboratory-love-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-checkouts-api-openapi.yml
- filename: laboratory-love-crowdfunding-api-openapi.yml
  format: yaml
  label: Laboratory Love Crowdfunding API
  slug: laboratory-love-crowdfunding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-crowdfunding-api-openapi.yml
- filename: laboratory-love-reference-api-openapi.yml
  format: yaml
  label: Laboratory Love Reference API
  slug: laboratory-love-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-reference-api-openapi.yml
- filename: laboratory-love-results-api-openapi.yml
  format: yaml
  label: Laboratory Love Results API
  slug: laboratory-love-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-results-api-openapi.yml
- filename: laboratory-love-testing-orders-api-openapi.yml
  format: yaml
  label: Laboratory Love Testing orders API
  slug: laboratory-love-testing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laboratory-love/openapi/laboratory-love-testing-orders-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Laboratory Love Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /crowdfund/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /testing/checkout
operation_count: 10
overview: 'Laboratory Love exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Laboratory Love
provider_slug: laboratory-love
slug: laboratory-love-agentic-access
source_filename: laboratory-love-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/laboratory-love-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /results\n  method: get\n  operationId: searchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /results/{id}\n  method: get\n  operationId: getResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytes\n  method: get\n  operationId:\
  \ listAnalytes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crowdfund\n  method: get\n  operationId: listCrowdfundingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crowdfund/{id}\n  method: get\n  operationId: getCrowdfundingProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crowdfund/{id}/checkout\n  method: post\n  operationId: createContributionCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /testing/tiers\n  method: get\n  operationId: listTestingTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /testing/checkout\n  method: post\n  operationId: createTestingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/{checkout_id}\n  method: get\n  operationId: getCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/laboratory-love/agentic-access/laboratory-love-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Consumer
- Testing
- Chemistry
- Open Data
---
