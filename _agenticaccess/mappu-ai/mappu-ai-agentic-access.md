---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: mappu-ai-agent-content-api-openapi.yml
  format: yaml
  label: Mappu Agent Content API
  slug: mappu-ai-agent-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mappu-ai/openapi/mappu-ai-agent-content-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mappu Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Mappu exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mappu
provider_slug: mappu-ai
slug: mappu-ai-agentic-access
source_filename: mappu-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mappu-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /agent-content/catalog.json\n  method: get\n  operationId: listPublicTravelContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-content/index.md\n  method: get\n  operationId: readPublicHomepage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-content/{segment1}/index.md\n\
  \  method: get\n  operationId: readPublicPage1Segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-content/{segment1}/{segment2}/index.md\n  method: get\n  operationId: readPublicPage2Segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-content/{segment1}/{segment2}/{segment3}/index.md\n  method: get\n  operationId: readPublicPage3Segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-content/{segment1}/{segment2}/{segment3}/{segment4}/index.md\n  method: get\n  operationId: readPublicPage4Segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /agent-content/{segment1}/{segment2}/{segment3}/{segment4}/{segment5}/index.md\n  method: get\n  operationId: readPublicPage5Segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mappu-ai/agentic-access/mappu-ai-agentic-access.yml
summary_line: 7 operations
tags:
- Travel
- Artificial Intelligence
- Audio Guide
- Mapping
- Mobile App
---
