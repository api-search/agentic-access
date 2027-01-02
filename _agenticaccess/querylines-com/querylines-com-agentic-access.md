---
acting_count: 0
action_class_counts:
  connected: 40
api_specs:
- filename: querylines-com-carriers-api-openapi.yml
  format: yaml
  label: QueryLines Carriers API
  slug: querylines-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-carriers-api-openapi.yml
- filename: querylines-com-cat-api-openapi.yml
  format: yaml
  label: QueryLines Cat API
  slug: querylines-com-cat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-cat-api-openapi.yml
- filename: querylines-com-citizens-api-openapi.yml
  format: yaml
  label: QueryLines Citizens API
  slug: querylines-com-citizens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-citizens-api-openapi.yml
- filename: querylines-com-compare-api-openapi.yml
  format: yaml
  label: QueryLines Compare API
  slug: querylines-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-compare-api-openapi.yml
- filename: querylines-com-coverage-api-openapi.yml
  format: yaml
  label: QueryLines Coverage API
  slug: querylines-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-coverage-api-openapi.yml
- filename: querylines-com-eligibility-api-openapi.yml
  format: yaml
  label: QueryLines Eligibility API
  slug: querylines-com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-eligibility-api-openapi.yml
- filename: querylines-com-enforcement-api-openapi.yml
  format: yaml
  label: QueryLines Enforcement API
  slug: querylines-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-enforcement-api-openapi.yml
- filename: querylines-com-financials-api-openapi.yml
  format: yaml
  label: QueryLines Financials API
  slug: querylines-com-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-financials-api-openapi.yml
- filename: querylines-com-hazard-api-openapi.yml
  format: yaml
  label: QueryLines Hazard API
  slug: querylines-com-hazard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-hazard-api-openapi.yml
- filename: querylines-com-insurers-api-openapi.yml
  format: yaml
  label: QueryLines Insurers API
  slug: querylines-com-insurers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-insurers-api-openapi.yml
- filename: querylines-com-lines-api-openapi.yml
  format: yaml
  label: QueryLines Lines API
  slug: querylines-com-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-lines-api-openapi.yml
- filename: querylines-com-litigation-api-openapi.yml
  format: yaml
  label: QueryLines Litigation API
  slug: querylines-com-litigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-litigation-api-openapi.yml
- filename: querylines-com-premium-api-openapi.yml
  format: yaml
  label: QueryLines Premium API
  slug: querylines-com-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-premium-api-openapi.yml
- filename: querylines-com-rates-api-openapi.yml
  format: yaml
  label: QueryLines Rates API
  slug: querylines-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-rates-api-openapi.yml
- filename: querylines-com-solvency-api-openapi.yml
  format: yaml
  label: QueryLines Solvency API
  slug: querylines-com-solvency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-solvency-api-openapi.yml
- filename: querylines-com-syndicates-api-openapi.yml
  format: yaml
  label: QueryLines Syndicates API
  slug: querylines-com-syndicates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querylines-com/openapi/querylines-com-syndicates-api-openapi.yml
consequence_counts:
  read: 40
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QueryLines Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'QueryLines exposes 40 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QueryLines
provider_slug: querylines-com
slug: querylines-com-agentic-access
source_filename: querylines-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/querylines-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 40\n  by_consequence:\n    read: 40\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/premium/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lines\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/citizens/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/lines\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/premium\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/premium/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insurers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/citizens/pif\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/citizens/depopulation\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/footprint\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cat/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cat/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cat/counties\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cat/exposure\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cat/impact\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hazard/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hazard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hazard/premium\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solvency/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/solvency\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/activity\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates/vs-premium\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syndicates/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syndicates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financials/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/financials\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financials/reinsurers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/financials/distress\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/litigation/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/litigation\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/querylines-com/agentic-access/querylines-com-agentic-access.yml
summary_line: 40 operations
tags:
- Insurance
- Data
- Surplus-lines
- Markets
---
