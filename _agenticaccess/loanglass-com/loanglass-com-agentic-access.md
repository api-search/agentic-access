---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 18
api_specs:
- filename: loanglass-com-checks-api-openapi.yml
  format: yaml
  label: LoanGlass Checks API
  slug: loanglass-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-checks-api-openapi.yml
- filename: loanglass-com-free-api-openapi.yml
  format: yaml
  label: LoanGlass Free API
  slug: loanglass-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-free-api-openapi.yml
- filename: loanglass-com-home-equity-api-openapi.yml
  format: yaml
  label: LoanGlass Home equity API
  slug: loanglass-com-home-equity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-home-equity-api-openapi.yml
- filename: loanglass-com-lenders-api-openapi.yml
  format: yaml
  label: LoanGlass Lenders API
  slug: loanglass-com-lenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-lenders-api-openapi.yml
- filename: loanglass-com-rates-and-offers-api-openapi.yml
  format: yaml
  label: LoanGlass Rates and offers API
  slug: loanglass-com-rates-and-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-rates-and-offers-api-openapi.yml
consequence_counts:
  read: 18
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LoanGlass Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'LoanGlass exposes 22 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LoanGlass
provider_slug: loanglass-com
slug: loanglass-com-agentic-access
source_filename: loanglass-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/loanglass-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 18\n    acting: 4\n  by_consequence:\n    read: 18\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/rates\n  method: get\n  operationId: get_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/states\n  method: get\n  operationId: get_rates_states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers\n  method: get\n  operationId:\
  \ get_offers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/costs\n  method: get\n  operationId: get_costs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lenders/search\n  method: get\n  operationId: get_lenders_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lenders/{id}\n  method: get\n  operationId: get_lenders_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lenders/compare\n  method: get\n  operationId: get_lenders_compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/lenders/best\n  method: get\n  operationId: get_lenders_best\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lenders/odds\n  method: get\n  operationId: get_lenders_odds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes/check\n  method: post\n  operationId: post_quotes_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/loan-estimates/check\n  method: post\n  operationId: post_loan_estimates_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/loan-estimates/read\n  method: post\n  operationId: post_loan_estimates_read\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/loan-estimates/compare\n  method: post\n  operationId: post_loan_estimates_compare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/helocs\n  method: get\n  operationId: get_helocs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/home-equity-loans\n  method: get\n  operationId: get_home_equity_loans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/benchmarks\n  method: get\n  operationId: get_benchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/benchmarks/history\n  method: get\n  operationId: get_benchmarks_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/benchmarks/point-cost\n  method: get\n  operationId: get_benchmarks_point_cost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/market/summary\n  method: get\n  operationId: get_market_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/lock-advisory\n  method: get\n  operationId: get_market_lock_advisory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference\n  method: get\n  operationId: get_reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/loanglass-com/agentic-access/loanglass-com-agentic-access.yml
summary_line: 22 operations · 4 acting
tags:
- Company
- Mortgage
- Finance
- Rates
- Real-Time
---
