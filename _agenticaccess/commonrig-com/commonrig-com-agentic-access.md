---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: commonrig-com-a2a-api-openapi.yml
  format: yaml
  label: CommonRig A2a API
  slug: commonrig-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-a2a-api-openapi.yml
- filename: commonrig-com-beacon-api-openapi.yml
  format: yaml
  label: CommonRig Beacon API
  slug: commonrig-com-beacon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-beacon-api-openapi.yml
- filename: commonrig-com-buy-api-openapi.yml
  format: yaml
  label: CommonRig Buy API
  slug: commonrig-com-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-buy-api-openapi.yml
- filename: commonrig-com-check-api-openapi.yml
  format: yaml
  label: CommonRig Check API
  slug: commonrig-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-check-api-openapi.yml
- filename: commonrig-com-checkout-api-openapi.yml
  format: yaml
  label: CommonRig Checkout API
  slug: commonrig-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-checkout-api-openapi.yml
- filename: commonrig-com-commonrig-store-api-openapi.yml
  format: yaml
  label: CommonRig CommonRig Store API
  slug: commonrig-com-commonrig-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-commonrig-store-api-openapi.yml
- filename: commonrig-com-doctor-api-openapi.yml
  format: yaml
  label: CommonRig Doctor API
  slug: commonrig-com-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-doctor-api-openapi.yml
- filename: commonrig-com-kit-api-openapi.yml
  format: yaml
  label: CommonRig Kit API
  slug: commonrig-com-kit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-kit-api-openapi.yml
- filename: commonrig-com-licence-api-openapi.yml
  format: yaml
  label: CommonRig Licence API
  slug: commonrig-com-licence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-licence-api-openapi.yml
- filename: commonrig-com-sample-api-openapi.yml
  format: yaml
  label: CommonRig Sample API
  slug: commonrig-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-sample-api-openapi.yml
- filename: commonrig-com-score-api-openapi.yml
  format: yaml
  label: CommonRig Score API
  slug: commonrig-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-score-api-openapi.yml
- filename: commonrig-com-stats-api-openapi.yml
  format: yaml
  label: CommonRig Stats API
  slug: commonrig-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-stats-api-openapi.yml
- filename: commonrig-com-updates-api-openapi.yml
  format: yaml
  label: CommonRig Updates API
  slug: commonrig-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonrig-com/openapi/commonrig-com-updates-api-openapi.yml
consequence_counts:
  physical: 3
  read: 7
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CommonRig Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/btcpay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/stripe
operation_count: 15
overview: 'CommonRig exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 5 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CommonRig
provider_slug: commonrig-com
slug: commonrig-com-agentic-access
source_filename: commonrig-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/commonrig-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 7\n    acting: 8\n  by_consequence:\n    read: 7\n    physical: 3\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kit\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout/stripe\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout/btcpay\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/doctor/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/licence/activate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/updates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/updates/packs/{version}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/score\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/beacon\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/buy/x402\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/commonrig-com/agentic-access/commonrig-com-agentic-access.yml
summary_line: 15 operations · 8 acting
tags:
- Company
- AI Agents
- Claude Code
- Codex
- Developer Tools
- Agent Rules
- Agent Skills
- Coding Agents
- x402
---
