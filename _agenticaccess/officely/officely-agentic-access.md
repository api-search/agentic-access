---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: officely-directory-api-openapi.yml
  format: yaml
  label: Officely Directory API
  slug: officely-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-directory-api-openapi.yml
- filename: officely-insights-api-openapi.yml
  format: yaml
  label: Officely Insights API
  slug: officely-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-insights-api-openapi.yml
- filename: officely-offices-api-openapi.yml
  format: yaml
  label: Officely Offices API
  slug: officely-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-offices-api-openapi.yml
- filename: officely-work-statuses-api-openapi.yml
  format: yaml
  label: Officely Work statuses API
  slug: officely-work-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/officely/openapi/officely-work-statuses-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Officely Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Officely exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Officely
provider_slug: officely
slug: officely-agentic-access
source_filename: officely-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/officely-reporting-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/offices\n  method: get\n  operationId: listOffices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/work-statuses\n  method: get\n  operationId: listWorkStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/offices\n  method: get\n  operationId:\
  \ getOfficeInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/people\n  method: get\n  operationId: listPeopleInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/people/{userId}\n  method: get\n  operationId: getPersonInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/people/{userId}/attendance\n  method: get\n  operationId: getPersonAttendance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/insights/work-statuses\n  method: get\n  operationId: listInsightsWorkStatuses\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams\n  method: get\n  operationId: listTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/officely/agentic-access/officely-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Workplace Management
- Desk Booking
- Room Booking
- Hybrid Work
- Facilities
- MCP
- Webhook
---
