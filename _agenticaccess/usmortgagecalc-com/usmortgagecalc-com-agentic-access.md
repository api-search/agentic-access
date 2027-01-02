---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 32
api_specs:
- filename: usmortgagecalc-com-calculations-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Calculations API
  slug: usmortgagecalc-com-calculations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-calculations-api-openapi.yml
- filename: usmortgagecalc-com-meta-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Meta API
  slug: usmortgagecalc-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-meta-api-openapi.yml
- filename: usmortgagecalc-com-reference-api-openapi.yml
  format: yaml
  label: Mortgage Calculator USA Reference API
  slug: usmortgagecalc-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usmortgagecalc-com/openapi/usmortgagecalc-com-reference-api-openapi.yml
consequence_counts:
  read: 32
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mortgage Calculator USA Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Mortgage Calculator USA exposes 34 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mortgage Calculator USA
provider_slug: usmortgagecalc-com
slug: usmortgagecalc-com-agentic-access
source_filename: usmortgagecalc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/usmortgagecalc-com-openapi.json, openapi/usmortgagecalc-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 32\n    acting: 2\n  by_consequence:\n    read: 32\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/calculate-mortgage\n  method: post\n  operationId: calculate_mortgage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-amortization\n  method: post\n  operationId: calculate_amortization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-pmi\n  method: post\n  operationId: calculate_pmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-property-tax\n  method: post\n  operationId: calculate_property_tax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-affordability\n  method: post\n  operationId: calculate_affordability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-refinance\n  method: post\n  operationId: calculate_refinance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/estimate-closing-costs\n  method: post\n  operationId: estimate_closing_costs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-rent-vs-buy\n  method: post\n  operationId: calculate_rent_vs_buy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare-loans\n  method: post\n  operationId: compare_loans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/get-state-mortgage-rules\n  method: post\n  operationId: get_state_mortgage_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/list-states\n  method: post\n  operationId: list_states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/states\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/states/{state}\n  method: get\n  operationId: getStateRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/assumptions\n  method: get\n  operationId: getAssumptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates\n  method: get\n  operationId:\
  \ getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-mortgage\n  method: post\n  operationId: calculate_mortgage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-amortization\n  method: post\n  operationId: calculate_amortization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-pmi\n  method: post\n  operationId: calculate_pmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-property-tax\n  method: post\n  operationId: calculate_property_tax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-affordability\n  method: post\n  operationId: calculate_affordability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-refinance\n  method: post\n  operationId: calculate_refinance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/estimate-closing-costs\n  method: post\n  operationId: estimate_closing_costs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calculate-rent-vs-buy\n  method: post\n  operationId: calculate_rent_vs_buy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare-loans\n  method: post\n  operationId: compare_loans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/get-state-mortgage-rules\n  method: post\n  operationId: get_state_mortgage_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/list-states\n  method: post\n  operationId: list_states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/states\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/states/{state}\n  method: get\n  operationId: getStateRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/assumptions\n  method: get\n  operationId: getAssumptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates\n  method: get\n  operationId:\
  \ getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/company\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/usmortgagecalc-com/agentic-access/usmortgagecalc-com-agentic-access.yml
summary_line: 34 operations · 2 acting
tags:
- Company
- Mortgage
- Calculator
- Finance
---
