---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: mdprint-app-ask-api-openapi.yml
  format: yaml
  label: mdprint Ask API
  slug: mdprint-app-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdprint-app/openapi/mdprint-app-ask-api-openapi.yml
- filename: mdprint-app-docs-api-openapi.yml
  format: yaml
  label: mdprint Docs API
  slug: mdprint-app-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdprint-app/openapi/mdprint-app-docs-api-openapi.yml
- filename: mdprint-app-examples-api-openapi.yml
  format: yaml
  label: mdprint Examples API
  slug: mdprint-app-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdprint-app/openapi/mdprint-app-examples-api-openapi.yml
- filename: mdprint-app-info-api-openapi.yml
  format: yaml
  label: mdprint Info API
  slug: mdprint-app-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdprint-app/openapi/mdprint-app-info-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mdprint Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'mdprint exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mdprint
provider_slug: mdprint-app
slug: mdprint-app-agentic-access
source_filename: mdprint-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mdprint-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/info\n  method: get\n  operationId: getProductInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/examples\n  method: get\n  operationId: getExamples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/docs\n  method: get\n  operationId: getDocs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: searchPublicDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: searchPublicDocsNlweb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mdprint-app/agentic-access/mdprint-app-agentic-access.yml
summary_line: 5 operations
tags:
- Tool
- Markdown
- PDF
- Privacy
- Open Source
---
