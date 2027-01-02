---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: sbox-watch-analytics-api-openapi.yml
  format: yaml
  label: s&box Watch Analytics API
  slug: sbox-watch-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sbox-watch/openapi/sbox-watch-analytics-api-openapi.yml
- filename: sbox-watch-public-data-api-openapi.yml
  format: yaml
  label: s&box Watch Public data API
  slug: sbox-watch-public-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sbox-watch/openapi/sbox-watch-public-data-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: s&box Watch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 's&box Watch exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: s&box Watch
provider_slug: sbox-watch
slug: sbox-watch-agentic-access
source_filename: sbox-watch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/sbox-watch-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/dashboard\n  method: get\n  operationId: getDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: searchEcosystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/packages/{kind}/{ident}\n  method: get\n  operationId: getPackageDetail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{id}\n  method: get\n  operationId: getServerDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{ident}\n  method: get\n  operationId: getOrganizationDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activity-history\n  method: get\n  operationId: getActivityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/packages\n  method: get\n  operationId: searchAnalyticsEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/packages/{kind}/{ident}\n  method: get\n  operationId: getPackageAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/organizations/{ident}\n  method: get\n  operationId: getOrganizationAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/activity-history\n  method: get\n  operationId: getDailyActivePlayerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sbox-watch/agentic-access/sbox-watch-agentic-access.yml
summary_line: 11 operations
tags:
- Gaming
- Analytics
- Real-Time
- Community
- Sandbox
---
