---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: sfomo-ai-data-api-openapi.yml
  format: yaml
  label: Bay Area Events Data API
  slug: sfomo-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-data-api-openapi.yml
- filename: sfomo-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Bay Area Events Llms.txt API
  slug: sfomo-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-llms-txt-api-openapi.yml
- filename: sfomo-ai-status-api-openapi.yml
  format: yaml
  label: Bay Area Events Status API
  slug: sfomo-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sfomo-ai/openapi/sfomo-ai-status-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bay Area Events Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Bay Area Events exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bay Area Events
provider_slug: sfomo-ai
slug: sfomo-ai-agentic-access
source_filename: sfomo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sfomo-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /data/events.json\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/events_rest.json\n  method: get\n  operationId: getLaterEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/changes.json\n  method: get\n  operationId: getChanges\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/coverage.json\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sfomo-ai/agentic-access/sfomo-ai-agentic-access.yml
summary_line: 6 operations
tags:
- Event
- Bay Area
- Calendar
- Free
- OpenAPI
---
