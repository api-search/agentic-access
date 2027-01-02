---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: eloai-io-days-api-openapi.yml
  format: yaml
  label: Elo Days API
  slug: eloai-io-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-days-api-openapi.yml
- filename: eloai-io-me-api-openapi.yml
  format: yaml
  label: Elo Me API
  slug: eloai-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-me-api-openapi.yml
- filename: eloai-io-meals-api-openapi.yml
  format: yaml
  label: Elo Meals API
  slug: eloai-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-meals-api-openapi.yml
- filename: eloai-io-sleep-api-openapi.yml
  format: yaml
  label: Elo Sleep API
  slug: eloai-io-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-sleep-api-openapi.yml
- filename: eloai-io-tasks-api-openapi.yml
  format: yaml
  label: Elo Tasks API
  slug: eloai-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-tasks-api-openapi.yml
- filename: eloai-io-workouts-api-openapi.yml
  format: yaml
  label: Elo Workouts API
  slug: eloai-io-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloai-io/openapi/eloai-io-workouts-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Elo exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elo
provider_slug: eloai-io
slug: eloai-io-agentic-access
source_filename: eloai-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/eloai-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/days\n  method: get\n  operationId: get_days\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sleep\n  method: get\n  operationId: get_sleep\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meals\n  method: get\n  operationId: get_meals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workouts\n  method: get\n  operationId: get_workouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: get_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/eloai-io/agentic-access/eloai-io-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Personal Productivity
- Health Data
- Wellness
- Mobile App
- Personal Data
- MCP
- A2A
- read-only API
- AI Assistant
---
