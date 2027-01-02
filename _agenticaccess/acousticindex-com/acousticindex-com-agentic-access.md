---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: acousticindex-com-materials-api-openapi.yml
  format: yaml
  label: Acoustic Index Materials API
  slug: acousticindex-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acousticindex-com/openapi/acousticindex-com-materials-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Acoustic Index Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Acoustic Index exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Acoustic Index
provider_slug: acousticindex-com
slug: acousticindex-com-agentic-access
source_filename: acousticindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/acousticindex-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/materials/search\n  method: get\n  operationId: searchMaterials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materials\n  method: get\n  operationId: batchGetMaterials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materials/{id}\n  method: get\n  operationId:\
  \ getMaterial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/search\n  method: get\n  operationId: searchPublicProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/compare-products\n  method: get\n  operationId: comparePublicProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/acousticindex-com/agentic-access/acousticindex-com-agentic-access.yml
summary_line: 5 operations
tags:
- Acoustics
- Building Materials
- Architecture
- Construction
- Room Acoustics
- Material Data
- MCP
- Company
---
