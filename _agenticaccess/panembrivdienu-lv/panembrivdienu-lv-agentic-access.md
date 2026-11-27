---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: panembrivdienu-lv-calendar-api-openapi.yml
  format: yaml
  label: Paņem brīvdienu Calendar API
  slug: panembrivdienu-lv-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panembrivdienu-lv/openapi/panembrivdienu-lv-calendar-api-openapi.yml
- filename: panembrivdienu-lv-entitlement-api-openapi.yml
  format: yaml
  label: Paņem brīvdienu Entitlement API
  slug: panembrivdienu-lv-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panembrivdienu-lv/openapi/panembrivdienu-lv-entitlement-api-openapi.yml
- filename: panembrivdienu-lv-health-api-openapi.yml
  format: yaml
  label: Paņem brīvdienu Health API
  slug: panembrivdienu-lv-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panembrivdienu-lv/openapi/panembrivdienu-lv-health-api-openapi.yml
- filename: panembrivdienu-lv-optimize-api-openapi.yml
  format: yaml
  label: Paņem brīvdienu Optimize API
  slug: panembrivdienu-lv-optimize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panembrivdienu-lv/openapi/panembrivdienu-lv-optimize-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paņem brīvdienu Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Paņem brīvdienu exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paņem brīvdienu
provider_slug: panembrivdienu-lv
slug: panembrivdienu-lv-agentic-access
source_filename: panembrivdienu-lv-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/panembrivdienu-lv-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/calendar/{year}/holidays\n  method: get\n  operationId: listHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calendar/{year}/statistics\n  method: get\n  operationId: getCalendarStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/optimize\n\
  \  method: post\n  operationId: optimizeLeave\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/entitlement\n  method: post\n  operationId: estimateEntitlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/panembrivdienu-lv/agentic-access/panembrivdienu-lv-agentic-access.yml
summary_line: 5 operations
tags:
- Calendar
- Latvia
- Holidays
- Workdays
- Planner
---
