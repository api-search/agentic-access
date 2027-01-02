---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: productclank-com-content-api-openapi.yml
  format: yaml
  label: ProductClank Content API
  slug: productclank-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-content-api-openapi.yml
- filename: productclank-com-directory-api-openapi.yml
  format: yaml
  label: ProductClank Directory API
  slug: productclank-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-directory-api-openapi.yml
- filename: productclank-com-payments-api-openapi.yml
  format: yaml
  label: ProductClank Payments API
  slug: productclank-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-payments-api-openapi.yml
- filename: productclank-com-social-api-openapi.yml
  format: yaml
  label: ProductClank Social API
  slug: productclank-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productclank-com/openapi/productclank-com-social-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProductClank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'ProductClank exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProductClank
provider_slug: productclank-com
slug: productclank-com-agentic-access
source_filename: productclank-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/productclank-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/boost\n  method: post\n  operationId: boost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/boost-trial\n  method: post\n  operationId: boostTrial\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/content-campaign\n  method: post\n  operationId: contentCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/product-listing\n  method: post\n  operationId: productListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/purchases\n  method: get\n  operationId: purchasesLookup\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/productclank-com/agentic-access/productclank-com-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Company
- Growth
- Community
- Marketing
- Platform
---
