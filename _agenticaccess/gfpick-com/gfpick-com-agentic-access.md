---
acting_count: 9
action_class_counts:
  acting: 9
api_specs:
- filename: gfpick-com-gcc-api-openapi.yml
  format: yaml
  label: GF Pick Gcc API
  slug: gfpick-com-gcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-gcc-api-openapi.yml
- filename: gfpick-com-saudi-api-openapi.yml
  format: yaml
  label: GF Pick Saudi API
  slug: gfpick-com-saudi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-saudi-api-openapi.yml
- filename: gfpick-com-x402-api-openapi.yml
  format: yaml
  label: GF Pick X402 API
  slug: gfpick-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gfpick-com/openapi/gfpick-com-x402-api-openapi.yml
consequence_counts:
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GF Pick Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'GF Pick exposes 9 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GF Pick
provider_slug: gfpick-com
slug: gfpick-com-agentic-access
source_filename: gfpick-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gfpick-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 9\n  by_consequence:\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /free/gcc-profit-check\n  method: post\n  operationId: free_profit_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sa/landed-cost\n  method: post\n  operationId: sa_landed_cost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gcc/opportunity-score\n  method: post\n  operationId: gcc_opportunity_score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gcc/product-decision\n  method: post\n  operationId: gcc_product_decision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gcc/portfolio-rank\n  method: post\n  operationId:\
  \ gcc_portfolio_rank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/gcc/merchant-pack\n  method: post\n  operationId: gcc_merchant_pack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/agent-pilot\n  method: post\n  operationId: x402_agent_pilot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/x402/agent-growth\n  method: post\n  operationId: x402_agent_growth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x402/agent-scale\n  method: post\n  operationId: x402_agent_scale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gfpick-com/agentic-access/gfpick-com-agentic-access.yml
summary_line: 9 operations · 9 acting
tags:
- Shopping
- Global Sourcing
---
