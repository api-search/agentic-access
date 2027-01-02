---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: sovrnti-io-builders-api-openapi.yml
  format: yaml
  label: Sovrnti Builders API
  slug: sovrnti-io-builders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-builders-api-openapi.yml
- filename: sovrnti-io-geographies-api-openapi.yml
  format: yaml
  label: Sovrnti Geographies API
  slug: sovrnti-io-geographies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-geographies-api-openapi.yml
- filename: sovrnti-io-markets-api-openapi.yml
  format: yaml
  label: Sovrnti Markets API
  slug: sovrnti-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-markets-api-openapi.yml
- filename: sovrnti-io-products-api-openapi.yml
  format: yaml
  label: Sovrnti Products API
  slug: sovrnti-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sovrnti-io/openapi/sovrnti-io-products-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sovrnti Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Sovrnti exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sovrnti
provider_slug: sovrnti-io
slug: sovrnti-io-agentic-access
source_filename: sovrnti-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sovrnti-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/geographies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{market}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{market}/snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{market}/capaindex\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{market}/sovrntimax\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{market}/delta\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - Market.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/compare\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Product.Read.All\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builders/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Builder.Read.Self\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/builders/submissions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Builder.Write.Self\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/builders/submissions\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Builder.Read.Self\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sovrnti-io/agentic-access/sovrnti-io-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Sovereign
- Benchmarking
- Artificial Intelligence
- Decision Support
- Technology
---
