---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: andro-io-apps-api-openapi.yml
  format: yaml
  label: Andro.io Apps API
  slug: andro-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-apps-api-openapi.yml
- filename: andro-io-categories-api-openapi.yml
  format: yaml
  label: Andro.io Categories API
  slug: andro-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-categories-api-openapi.yml
- filename: andro-io-developers-api-openapi.yml
  format: yaml
  label: Andro.io Developers API
  slug: andro-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-developers-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Andro.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Andro.io exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Andro.io
provider_slug: andro-io
slug: andro-io-agentic-access
source_filename: andro-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/andro-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /apps/search\n  method: get\n  operationId: searchApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{ref}\n  method: get\n  operationId: getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{id}/apps\n  method: get\n  operationId: getCategoryApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers\n  method: get\n  operationId: listDevelopers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /developers/{id}\n  method: get\n  operationId: getDeveloper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/andro-io/agentic-access/andro-io-agentic-access.yml
summary_line: 6 operations
tags:
- Android
- Mobile App
- App Catalog
- Google Play
- App Discovery
- Developers
- MCP
- Read Only
---
