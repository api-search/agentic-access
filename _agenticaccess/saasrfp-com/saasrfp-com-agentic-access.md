---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: saasrfp-com-bids-api-openapi.yml
  format: yaml
  label: SaaS RFP Bids API
  slug: saasrfp-com-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-bids-api-openapi.yml
- filename: saasrfp-com-me-api-openapi.yml
  format: yaml
  label: SaaS RFP Me API
  slug: saasrfp-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-me-api-openapi.yml
- filename: saasrfp-com-products-api-openapi.yml
  format: yaml
  label: SaaS RFP Products API
  slug: saasrfp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-products-api-openapi.yml
- filename: saasrfp-com-rfps-api-openapi.yml
  format: yaml
  label: SaaS RFP Rfps API
  slug: saasrfp-com-rfps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-rfps-api-openapi.yml
- filename: saasrfp-com-search-api-openapi.yml
  format: yaml
  label: SaaS RFP Search API
  slug: saasrfp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-search-api-openapi.yml
- filename: saasrfp-com-vendors-api-openapi.yml
  format: yaml
  label: SaaS RFP Vendors API
  slug: saasrfp-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-vendors-api-openapi.yml
consequence_counts:
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SaaS RFP Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'SaaS RFP exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SaaS RFP
provider_slug: saasrfp-com
slug: saasrfp-com-agentic-access
source_filename: saasrfp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/saasrfp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 9\n    acting: 5\n  by_consequence:\n    read: 9\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/vendors\n  method: get\n  operationId: listVendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors/{slug}\n  method: get\n  operationId: getVendor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfps\n  method: get\n\
  \  operationId: listRfps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfps\n  method: post\n  operationId: postRfps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rfps/{slug}\n  method: get\n  operationId: getRfp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfps/{slug}\n  method: patch\n  operationId: setRfpStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rfps/{slug}/bids\n  method: post\n  operationId: submitBid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{slug}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bids/{id}\n  method: get\n  operationId: getBid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bids/{id}\n  method: patch\n  operationId: setBidStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search\n  method: get\n  operationId: searchAll\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/saasrfp-com/agentic-access/saasrfp-com-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Software-as-a-Service
- Marketplace
- Procurement
- Pricing
- B2B
---
