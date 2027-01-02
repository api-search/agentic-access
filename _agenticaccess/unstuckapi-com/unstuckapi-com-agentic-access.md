---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: unstuckapi-com-balance-api-openapi.yml
  format: yaml
  label: Unstuck Balance API
  slug: unstuckapi-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-balance-api-openapi.yml
- filename: unstuckapi-com-checkout-api-openapi.yml
  format: yaml
  label: Unstuck Checkout API
  slug: unstuckapi-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-checkout-api-openapi.yml
- filename: unstuckapi-com-tools-api-openapi.yml
  format: yaml
  label: Unstuck Tools API
  slug: unstuckapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstuckapi-com/openapi/unstuckapi-com-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Unstuck Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout
operation_count: 4
overview: 'Unstuck exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unstuck
provider_slug: unstuckapi-com
slug: unstuckapi-com-agentic-access
source_filename: unstuckapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/unstuckapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout\n  method: post\n\
  \  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/web_search\n  method: post\n  operationId: web_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/unstuckapi-com/agentic-access/unstuckapi-com-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Lead Generation
- AI Agents
- Data API
- Pay-per-call
- Market Research
- SEC Data
---
