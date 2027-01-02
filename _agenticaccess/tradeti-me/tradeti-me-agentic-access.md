---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: tradeti-me-exchanges-api-openapi.yml
  format: yaml
  label: Trade Time Exchanges API
  slug: tradeti-me-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-exchanges-api-openapi.yml
- filename: tradeti-me-health-api-openapi.yml
  format: yaml
  label: Trade Time Health API
  slug: tradeti-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-health-api-openapi.yml
- filename: tradeti-me-status-api-openapi.yml
  format: yaml
  label: Trade Time Status API
  slug: tradeti-me-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-status-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trade Time Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Trade Time exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trade Time
provider_slug: tradeti-me
slug: tradeti-me-agentic-access
source_filename: tradeti-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradeti-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges\n  method: get\n  operationId: listExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/{id}\n  method: get\n  operationId: getExchange\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/{id}/holidays\n  method: get\n  operationId: getExchangeHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/{id}/sessions\n  method: get\n  operationId: getExchangeSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/{id}/status\n  method: get\n  operationId: getExchangeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getAllStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradeti-me/agentic-access/tradeti-me-agentic-access.yml
summary_line: 7 operations
tags:
- Finance
- Markets
- Open Source
- Free
- Timezone
---
