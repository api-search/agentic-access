---
acting_count: 4
action_class_counts:
  acting: 4
api_specs:
- filename: monarkgate-tech-attest-api-openapi.yml
  format: yaml
  label: MONARK Attest API
  slug: monarkgate-tech-attest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-attest-api-openapi.yml
- filename: monarkgate-tech-calibrate-api-openapi.yml
  format: yaml
  label: MONARK Calibrate API
  slug: monarkgate-tech-calibrate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-calibrate-api-openapi.yml
- filename: monarkgate-tech-cascade-api-openapi.yml
  format: yaml
  label: MONARK Cascade API
  slug: monarkgate-tech-cascade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-cascade-api-openapi.yml
- filename: monarkgate-tech-gate-api-openapi.yml
  format: yaml
  label: MONARK Gate API
  slug: monarkgate-tech-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarkgate-tech/openapi/monarkgate-tech-gate-api-openapi.yml
consequence_counts:
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MONARK Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'MONARK exposes 4 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MONARK
provider_slug: monarkgate-tech
slug: monarkgate-tech-agentic-access
source_filename: monarkgate-tech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/monarkgate-tech-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 4\n  by_consequence:\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /gate\n  method: post\n  operationId: gate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cascade\n  method: post\n  operationId: cascade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attest\n  method: post\n  operationId: attest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calibrate\n  method: post\n  operationId: calibrate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/monarkgate-tech/agentic-access/monarkgate-tech-agentic-access.yml
summary_line: 4 operations · 4 acting
tags:
- Artificial Intelligence
- DeFi
- Gatekeeping
- Platform
- Company
---
