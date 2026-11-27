---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: connectmeguru-com-agentic-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Agentic API
  slug: connectmeguru-com-agentic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-agentic-api-openapi.yml
- filename: connectmeguru-com-discount-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Discount API
  slug: connectmeguru-com-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-discount-api-openapi.yml
- filename: connectmeguru-com-products-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Products API
  slug: connectmeguru-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-products-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ConnectMeGuru Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agentic/checkout
operation_count: 7
overview: 'ConnectMeGuru exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ConnectMeGuru
provider_slug: connectmeguru-com
slug: connectmeguru-com-agentic-access
source_filename: connectmeguru-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/connectmeguru-com-agentic-api-openapi.yml, openapi/connectmeguru-com-discount-api-openapi.yml,\n  openapi/connectmeguru-com-products-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 2\n    physical: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agentic/auth/request-otp\n  method: post\n  operationId: requestAgentOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/agentic/auth/verify-otp\n  method: post\n  operationId: verifyAgentOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agentic/checkout\n  method: post\n  operationId: createAgenticCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agentic/order/{invoiceId}\n  method: get\n  operationId: getAgenticOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discount/available\n  method: get\n  operationId: getAvailableCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/discount/validate\n  method: post\n  operationId: validateDiscount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/search\n  method: get\n  operationId: searchEsimPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/connectmeguru-com/agentic-access/connectmeguru-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- eSIM
- Travel
- Telecommunications
- Mobile Data
- Connectivity
- Wholesale
- MCP
- AI Agents
---
