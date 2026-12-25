---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: jurnie-io-meetings-api-openapi.yml
  format: yaml
  label: Jurnie Meetings API
  slug: jurnie-io-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-meetings-api-openapi.yml
- filename: jurnie-io-memory-api-openapi.yml
  format: yaml
  label: Jurnie Memory API
  slug: jurnie-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-memory-api-openapi.yml
- filename: jurnie-io-teamspaces-api-openapi.yml
  format: yaml
  label: Jurnie Teamspaces API
  slug: jurnie-io-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-teamspaces-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jurnie Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Jurnie exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jurnie
provider_slug: jurnie-io
slug: jurnie-io-agentic-access
source_filename: jurnie-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/jurnie-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/meetings/\n  method: get\n  operationId: meetings_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meetings/{id}/summary/\n  method: get\n  operationId: meetings_summary_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meetings/{id}/transcript/\n\
  \  method: get\n  operationId: meetings_transcript_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memory/claims/\n  method: get\n  operationId: memory_claims_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/memory/entities/\n  method: get\n  operationId: memory_entities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/teamspaces/\n  method: get\n  operationId: teamspaces_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jurnie-io/agentic-access/jurnie-io-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Meetings
- Meeting Notes
- Transcription
- Artificial Intelligence
- AI Agents
- MCP
- Productivity
- CRM
---
