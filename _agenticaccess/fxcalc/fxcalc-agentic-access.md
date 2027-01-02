---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: fxcalc-exchange-api-openapi.yml
  format: yaml
  label: fxCalc Exchange API
  slug: fxcalc-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-exchange-api-openapi.yml
- filename: fxcalc-health-api-openapi.yml
  format: yaml
  label: fxCalc Health API
  slug: fxcalc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-health-api-openapi.yml
- filename: fxcalc-quote-api-openapi.yml
  format: yaml
  label: fxCalc Quote API
  slug: fxcalc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-quote-api-openapi.yml
- filename: fxcalc-symbol-api-openapi.yml
  format: yaml
  label: fxCalc Symbol API
  slug: fxcalc-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-symbol-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: fxCalc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'fxCalc exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: fxCalc
provider_slug: fxcalc
slug: fxcalc-agentic-access
source_filename: fxcalc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/fxcalc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /Exchange/List\n  method: get\n  operationId: Exchange_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path: /Exchange/Get/FOREX\n  method: get\n  operationId: Exchange_Get_FOREX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path:\
  \ /Symbol/List/FOREX\n  method: get\n  operationId: Symbol_List_FOREX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path: /Symbol/Get/FOREX/{symbolCode}\n  method: get\n  operationId: Symbol_Get_FOREX_symbolCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path: /Quote/List/FOREX\n  method: get\n  operationId: Quote_List_FOREX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path: /Quote/Get/FOREX/{symbolCode}\n  method: get\n  operationId: Quote_Get_FOREX_symbolCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n    scope:\n    - forex.read\n- path: /Quote/List/FOREX/{symbolCode}\n  method: get\n  operationId: Quote_List_FOREX_symbolCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - forex.read\n"
source_yaml_url: https://artifacts.apis.io/fxcalc/agentic-access/fxcalc-agentic-access.yml
summary_line: 8 operations
tags:
- Finance
- Currency
- Data
- Conversion
---
