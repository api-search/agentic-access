---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: riskreward-pro-performance-api-openapi.yml
  format: yaml
  label: RiskReward Pro Performance API
  slug: riskreward-pro-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskreward-pro/openapi/riskreward-pro-performance-api-openapi.yml
- filename: riskreward-pro-position-size-api-openapi.yml
  format: yaml
  label: RiskReward Pro Position Size API
  slug: riskreward-pro-position-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskreward-pro/openapi/riskreward-pro-position-size-api-openapi.yml
- filename: riskreward-pro-risk-reward-api-openapi.yml
  format: yaml
  label: RiskReward Pro Risk Reward API
  slug: riskreward-pro-risk-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/riskreward-pro/openapi/riskreward-pro-risk-reward-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RiskReward Pro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/performance
operation_count: 3
overview: 'RiskReward Pro exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RiskReward Pro
provider_slug: riskreward-pro
slug: riskreward-pro-agentic-access
source_filename: riskreward-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/riskreward-pro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/position-size\n  method: post\n  operationId: calculate_position_size\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/risk-reward\n  method: post\n  operationId: calculate_net_risk_reward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/performance\n  method: post\n  operationId: analyze_trade_performance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/riskreward-pro/agentic-access/riskreward-pro-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Finance
- Cryptocurrency
- Trading
- Risk Management
- Journals
---
