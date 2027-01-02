---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: ticktape-cc-payment-api-openapi.yml
  format: yaml
  label: TickTape Payment API
  slug: ticktape-cc-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-payment-api-openapi.yml
- filename: ticktape-cc-preflight-api-openapi.yml
  format: yaml
  label: TickTape Preflight API
  slug: ticktape-cc-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-preflight-api-openapi.yml
- filename: ticktape-cc-wallets-api-openapi.yml
  format: yaml
  label: TickTape Wallets API
  slug: ticktape-cc-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticktape-cc/openapi/ticktape-cc-wallets-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TickTape Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/credits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/preflight_trade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/redeem
operation_count: 8
overview: 'TickTape exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TickTape
provider_slug: ticktape-cc
slug: ticktape-cc-agentic-access
source_filename: ticktape-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/ticktape-cc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/preflight_trade\n  method: get\n  operationId: preflightTradeGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preflight_trade\n  method: post\n  operationId: preflightTradePost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leaderboard\n  method: get\n  operationId: leaderboardGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/red_list\n  method: get\n  operationId: redListGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits\n  method: get\n  operationId: creditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits\n  method: post\n  operationId: creditsPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/redeem\n  method: post\n  operationId: redeemPromoCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preflight_copy\n  method: get\n  operationId: preflightCopyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ticktape-cc/agentic-access/ticktape-cc-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Preflight
- Agents
- Polymarket
- USDC
- trading safety
- Cryptocurrency
---
