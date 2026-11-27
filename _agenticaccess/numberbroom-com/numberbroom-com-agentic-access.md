---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: numberbroom-com-credits-api-openapi.yml
  format: yaml
  label: NumberBroom Credits API
  slug: numberbroom-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numberbroom-com/openapi/numberbroom-com-credits-api-openapi.yml
- filename: numberbroom-com-lists-api-openapi.yml
  format: yaml
  label: NumberBroom Lists API
  slug: numberbroom-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numberbroom-com/openapi/numberbroom-com-lists-api-openapi.yml
- filename: numberbroom-com-verify-api-openapi.yml
  format: yaml
  label: NumberBroom Verify API
  slug: numberbroom-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numberbroom-com/openapi/numberbroom-com-verify-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NumberBroom Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credits/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/lists
operation_count: 5
overview: 'NumberBroom exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NumberBroom
provider_slug: numberbroom-com
slug: numberbroom-com-agentic-access
source_filename: numberbroom-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/numberbroom-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 1\n    read: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/verify\n  method: post\n  operationId: verifyPhoneNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credits\n  method: get\n  operationId: getCreditBalance\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/checkout\n  method: post\n  operationId: createCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists\n  method: post\n  operationId: createListCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lists/{jobId}\n  method: get\n  operationId: getListStatus\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/numberbroom-com/agentic-access/numberbroom-com-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Phone
- Data
- Validation
- Scrubbing
- Real Estate
---
