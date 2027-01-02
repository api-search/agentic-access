---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: printdash-io-artwork-api-openapi.yml
  format: yaml
  label: Printdash Artwork API
  slug: printdash-io-artwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-artwork-api-openapi.yml
- filename: printdash-io-catalogue-api-openapi.yml
  format: yaml
  label: Printdash Catalogue API
  slug: printdash-io-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-catalogue-api-openapi.yml
- filename: printdash-io-pricing-api-openapi.yml
  format: yaml
  label: Printdash Pricing API
  slug: printdash-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-pricing-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Printdash Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Printdash exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Printdash
provider_slug: printdash-io
slug: printdash-io-agentic-access
source_filename: printdash-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/printdash-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/list_products\n  method: post\n  operationId: list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/search_products\n  method: post\n  operationId: search_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_product\n\
  \  method: post\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/match_options\n  method: post\n  operationId: match_options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/get_artwork_guide\n  method: post\n  operationId: get_artwork_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/get_artwork_requirements\n  method: post\n  operationId: get_artwork_requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /tools/price_job\n  method: post\n  operationId: price_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/price_quantities\n  method: post\n  operationId: price_quantities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/estimate_delivery\n  method: post\n  operationId: estimate_delivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/printdash-io/agentic-access/printdash-io-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Printing
- Print on Demand
- E-Commerce
- MCP
- AI Agents
- Pricing
- Australia
---
