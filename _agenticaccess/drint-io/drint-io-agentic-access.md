---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: drint-io-account-api-openapi.yml
  format: yaml
  label: Drint Account API
  slug: drint-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-account-api-openapi.yml
- filename: drint-io-dielines-api-openapi.yml
  format: yaml
  label: Drint Dielines API
  slug: drint-io-dielines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-dielines-api-openapi.yml
- filename: drint-io-mockups-api-openapi.yml
  format: yaml
  label: Drint Mockups API
  slug: drint-io-mockups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drint-io/openapi/drint-io-mockups-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Drint Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Drint exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Drint
provider_slug: drint-io
slug: drint-io-agentic-access
source_filename: drint-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/drint-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mockups\n  method: get\n  operationId: searchMockups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mockups/{id}\n  method: get\n  operationId: getMockup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dielines\n  method: get\n  operationId: listDielines\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dielines\n  method: post\n  operationId: createDieline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders\n  method: post\n  operationId: createRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/{id}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/drint-io/agentic-access/drint-io-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Company
- Packaging Design
- Mockups
- Dielines
- Print
- 3D
- Design Tools
- MCP
- Labeling Compliance
- Print on Demand
---
