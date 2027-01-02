---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: pivotbank-app-meta-api-openapi.yml
  format: yaml
  label: PivotBank Meta API
  slug: pivotbank-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-meta-api-openapi.yml
- filename: pivotbank-app-statements-api-openapi.yml
  format: yaml
  label: PivotBank Statements API
  slug: pivotbank-app-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pivotbank-app/openapi/pivotbank-app-statements-api-openapi.yml
consequence_counts:
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PivotBank Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'PivotBank exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PivotBank
provider_slug: pivotbank-app
slug: pivotbank-app-agentic-access
source_filename: pivotbank-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pivotbank-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 1\n    connected: 1\n  by_consequence:\n    write: 1\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/convert\n  method: post\n  operationId: convertStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/\n  method: get\n  operationId: apiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pivotbank-app/agentic-access/pivotbank-app-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- Finance
- Banking
- PDF Conversion
- Privacy
---
