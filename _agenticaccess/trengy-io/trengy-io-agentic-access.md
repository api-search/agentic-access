---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: trengy-io-account-api-openapi.yml
  format: yaml
  label: Trengy Account API
  slug: trengy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-account-api-openapi.yml
- filename: trengy-io-energy-api-openapi.yml
  format: yaml
  label: Trengy Energy API
  slug: trengy-io-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-energy-api-openapi.yml
consequence_counts:
  physical: 4
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trengy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy/order/{depositHash}/claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy/quote
operation_count: 12
overview: 'Trengy exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 1 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trengy
provider_slug: trengy-io
slug: trengy-io-agentic-access
source_filename: trengy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/trengy-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    physical: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /energy/info\n  method: get\n  operationId: getEnergyInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /energy/order/{depositHash}\n  method: get\n  operationId: getDepositOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /energy/order\n\
  \  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy/order/api/{id}\n  method: get\n  operationId: getApiOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/info\n  method: get\n  operationId: getAccountInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/balance\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /account/recharge-address\n  method: get\n  operationId: getRechargeAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/recharge-address/regenerate\n  method: post\n  operationId: regenerateRechargeAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy/orders\n  method: post\n  operationId: createOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /energy/orders\n  method: get\n  operationId: listApiOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /energy/quote\n  method: post\n  operationId: quoteOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy/order/{depositHash}/claim\n  method: post\n  operationId: claimDepositOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trengy-io/agentic-access/trengy-io-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Tron Energy
- USDT transfers
- Telegram Bot
- Energy Rental
- TRON
- MCP
- Blockchain
---
