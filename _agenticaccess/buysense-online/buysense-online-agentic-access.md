---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: buysense-online-products-api-openapi.yml
  format: yaml
  label: BuySense Products API
  slug: buysense-online-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-products-api-openapi.yml
- filename: buysense-online-quotes-api-openapi.yml
  format: yaml
  label: BuySense Quotes API
  slug: buysense-online-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-quotes-api-openapi.yml
- filename: buysense-online-rfqs-api-openapi.yml
  format: yaml
  label: BuySense Rfqs API
  slug: buysense-online-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-rfqs-api-openapi.yml
- filename: buysense-online-usage-api-openapi.yml
  format: yaml
  label: BuySense Usage API
  slug: buysense-online-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-usage-api-openapi.yml
- filename: buysense-online-watches-api-openapi.yml
  format: yaml
  label: BuySense Watches API
  slug: buysense-online-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buysense-online/openapi/buysense-online-watches-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BuySense Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'BuySense exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BuySense
provider_slug: buysense-online
slug: buysense-online-agentic-access
source_filename: buysense-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/buysense-online-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{slug}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes/compare\n  method:\
  \ post\n  operationId: compareQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rfqs\n  method: post\n  operationId: createRfq\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches\n  method: post\n  operationId: createPriceWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/buysense-online/agentic-access/buysense-online-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Product Search
- Price Comparison
- Quotation Analysis
- AI Agents
---
