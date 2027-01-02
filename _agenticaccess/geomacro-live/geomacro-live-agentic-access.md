---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: geomacro-live-finds-api-openapi.yml
  format: yaml
  label: Geomacro Finds API
  slug: geomacro-live-finds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-finds-api-openapi.yml
- filename: geomacro-live-health-api-openapi.yml
  format: yaml
  label: Geomacro Health API
  slug: geomacro-live-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-health-api-openapi.yml
- filename: geomacro-live-payments-api-openapi.yml
  format: yaml
  label: Geomacro Payments API
  slug: geomacro-live-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-payments-api-openapi.yml
- filename: geomacro-live-risk-stream-api-openapi.yml
  format: yaml
  label: Geomacro Risk Stream API
  slug: geomacro-live-risk-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-risk-stream-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Geomacro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/usdc-risk-gate
operation_count: 5
overview: 'Geomacro exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Geomacro
provider_slug: geomacro-live
slug: geomacro-live-agentic-access
source_filename: geomacro-live-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/geomacro-live-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/payments/usdc-risk-gate\n  method: get\n  operationId: evaluateUsdcRiskGateGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payments/usdc-risk-gate\n  method: post\n  operationId: evaluateUsdcRiskGatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk-stream/commercial-public-key\n  method: get\n  operationId: getCommercialPublicKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/finds\n  method: get\n  operationId: getPublicFinds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/geomacro-live/agentic-access/geomacro-live-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Geopolitics
- Macroeconomics
- Critical Minerals
- Risk Intelligence
---
