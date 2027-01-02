---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: switchwize-com-compute-api-openapi.yml
  format: yaml
  label: SwitchWize Compute API
  slug: switchwize-com-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchwize-com/openapi/switchwize-com-compute-api-openapi.yml
- filename: switchwize-com-datasets-api-openapi.yml
  format: yaml
  label: SwitchWize Datasets API
  slug: switchwize-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchwize-com/openapi/switchwize-com-datasets-api-openapi.yml
- filename: switchwize-com-switchwize-data-api-api-openapi.yml
  format: yaml
  label: SwitchWize SwitchWize Data API
  slug: switchwize-com-switchwize-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchwize-com/openapi/switchwize-com-switchwize-data-api-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SwitchWize Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'SwitchWize exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SwitchWize
provider_slug: switchwize-com
slug: switchwize-com-agentic-access
source_filename: switchwize-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/switchwize-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: list_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/approved-rates\n  method: get\n  operationId: get_approved_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/category-status\n\
  \  method: get\n  operationId: get_category_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/fund-state-tax-exempt\n  method: get\n  operationId: get_fund_state_tax_exempt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/state-tax-facts\n  method: get\n  operationId: get_state_tax_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/category-snapshot\n  method: get\n  operationId: get_category_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/released-records\n  method: get\n  operationId: get_released_records\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/mortgage-lender-ratings\n  method: get\n  operationId: get_mortgage_lender_ratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/investing-reviews\n  method: get\n  operationId: get_investing_reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/reward-value-ranges\n  method: get\n  operationId: get_reward_value_ranges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compute/post-tax-yield\n  method: post\n  operationId: compute_post_tax_yield\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/switchwize-com/agentic-access/switchwize-com-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Finance
- Banking
- Rates
- Consumer Tools
- Financial Technology
---
