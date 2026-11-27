---
acting_count: 6
action_class_counts:
  acting: 6
api_specs:
- filename: homerepairsestimator-com-calculate-api-openapi.yml
  format: yaml
  label: Home Repairs Estimator Calculate API
  slug: homerepairsestimator-com-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homerepairsestimator-com/openapi/homerepairsestimator-com-calculate-api-openapi.yml
consequence_counts:
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Home Repairs Estimator Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /calculate/plumbing-cost-calculator
operation_count: 6
overview: 'Home Repairs Estimator exposes 6 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Home Repairs Estimator
provider_slug: homerepairsestimator-com
slug: homerepairsestimator-com-agentic-access
source_filename: homerepairsestimator-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/homerepairsestimator-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 6\n  by_consequence:\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /calculate/hvac-cost-calculator\n  method: post\n  operationId: hvac_cost_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate/roofing-cost-calculator\n  method: post\n  operationId: roofing_cost_calculator\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate/plumbing-cost-calculator\n  method: post\n  operationId: plumbing_cost_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /calculate/electrical-cost-calculator\n  method: post\n  operationId: electrical_cost_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate/solar-cost-calculator\n  method: post\n  operationId: solar_cost_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calculate/water-heater-cost-calculator\n  method: post\n  operationId: water_heater_cost_calculator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/homerepairsestimator-com/agentic-access/homerepairsestimator-com-agentic-access.yml
summary_line: 6 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Homes
- Repairs
- Estimator
- Cost
- Tools
---
