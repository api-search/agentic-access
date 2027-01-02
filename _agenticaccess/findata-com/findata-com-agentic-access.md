---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: findata-com-companies-api-openapi.yml
  format: yaml
  label: FinData Companies API
  slug: findata-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-companies-api-openapi.yml
- filename: findata-com-corporate-actions-api-openapi.yml
  format: yaml
  label: FinData Corporate actions API
  slug: findata-com-corporate-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-corporate-actions-api-openapi.yml
- filename: findata-com-fundamentals-api-openapi.yml
  format: yaml
  label: FinData Fundamentals API
  slug: findata-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findata-com/openapi/findata-com-fundamentals-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FinData Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'FinData exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FinData
provider_slug: findata-com
slug: findata-com-agentic-access
source_filename: findata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/findata-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/companies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/companies/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/structured/companies/{cik}/coverage\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/structured/companies/{cik}/facts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/companies/{id}/metrics/series\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/companies/{id}/metrics/{metric}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - openid\n- path: /v1/companies/{id}/corporate-actions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n"
source_yaml_url: https://artifacts.apis.io/findata-com/agentic-access/findata-com-agentic-access.yml
summary_line: 8 operations
tags:
- Financial Data
- SEC Fundamentals
- Market Data
- Research
- SEC Filings
- MCP
---
