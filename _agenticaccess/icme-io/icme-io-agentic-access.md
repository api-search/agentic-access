---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: icme-io-checkitpaid-api-openapi.yml
  format: yaml
  label: ICME Labs Check It Paid API
  slug: icme-io-checkitpaid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icme-io/openapi/icme-io-checkitpaid-api-openapi.yml
- filename: icme-io-createuserx402-api-openapi.yml
  format: yaml
  label: ICME Labs Create User X402 API
  slug: icme-io-createuserx402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icme-io/openapi/icme-io-createuserx402-api-openapi.yml
- filename: icme-io-topupx402-api-openapi.yml
  format: yaml
  label: ICME Labs Top Up X402 API
  slug: icme-io-topupx402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icme-io/openapi/icme-io-topupx402-api-openapi.yml
consequence_counts:
  physical: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ICME Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkItPaid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/createUserX402
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/topUpX402
operation_count: 3
overview: 'ICME Labs exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ICME Labs
provider_slug: icme-io
slug: icme-io-agentic-access
source_filename: icme-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/icme-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/checkItPaid\n  method: post\n  operationId: checkItPaid\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/createUserX402\n  method: post\n  operationId: createUserX402\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/topUpX402\n  method: post\n  operationId: topUpX402\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/icme-io/agentic-access/icme-io-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Artificial Intelligence
- Verification
- Compliance
- Enterprise
- Security
- Company
---
