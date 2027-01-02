---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: registrai-cc-indices-api-openapi.yml
  format: yaml
  label: Registrai Indices API
  slug: registrai-cc-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-indices-api-openapi.yml
- filename: registrai-cc-members-api-openapi.yml
  format: yaml
  label: Registrai Members API
  slug: registrai-cc-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-members-api-openapi.yml
- filename: registrai-cc-paid-api-openapi.yml
  format: yaml
  label: Registrai Paid API
  slug: registrai-cc-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-paid-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Registrai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Registrai exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Registrai
provider_slug: registrai-cc
slug: registrai-cc-agentic-access
source_filename: registrai-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/registrai-cc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /indices\n  method: get\n  operationId: getIndices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices/{index}/hourly\n  method: get\n  operationId: getIndexHourly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/{id}/hourly\n  method: get\n  operationId: getMemberHourly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/hourly\n  method: get\n  operationId: listMembersHourly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /members/new\n  method: get\n  operationId: listNewMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/indices/{index}/hourly\n  method: get\n  operationId: paid_deep_index_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /paid/members/{id}/hourly\n  method: get\n  operationId: paid_deep_member_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/registrai-cc/agentic-access/registrai-cc-agentic-access.yml
summary_line: 8 operations
tags:
- Data
- Blockchain
- Directory
- Arc
---
