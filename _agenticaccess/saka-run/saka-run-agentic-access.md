---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: saka-run-account-api-openapi.yml
  format: yaml
  label: saka-run Account API
  slug: saka-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-account-api-openapi.yml
- filename: saka-run-data-api-openapi.yml
  format: yaml
  label: saka-run Data API
  slug: saka-run-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-data-api-openapi.yml
- filename: saka-run-sandbox-api-openapi.yml
  format: yaml
  label: saka-run Sandbox API
  slug: saka-run-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-sandbox-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: saka-run Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/data/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/data/quote
operation_count: 5
overview: 'saka-run exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: saka-run
provider_slug: saka-run
slug: saka-run-agentic-access
source_filename: saka-run-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/saka-run-account-api-openapi.yml, openapi/saka-run-data-api-openapi.yml, openapi/saka-run-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/account\n  method: get\n  operationId: getSakaAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/data/export\n  method: get\n  operationId: exportSakaPurchase\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/data/purchase\n  method: post\n  operationId: purchaseSakaBusinesses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n- path: /api/data/quote\n  method: post\n  operationId: quoteSakaBusinesses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n- path: /api/sandbox/quote\n\
  \  method: post\n  operationId: previewSakaSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n"
source_yaml_url: https://artifacts.apis.io/saka-run/agentic-access/saka-run-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- Data
- Prospecting
- Marketing
- Software-as-a-Service
---
