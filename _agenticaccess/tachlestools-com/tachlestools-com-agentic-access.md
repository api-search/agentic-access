---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: tachlestools-com-account-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Account API
  slug: tachlestools-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-account-api-openapi.yml
- filename: tachlestools-com-holidays-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Holidays API
  slug: tachlestools-com-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-holidays-api-openapi.yml
- filename: tachlestools-com-working-days-api-openapi.yml
  format: yaml
  label: Business Days API (Tachles Tools) Working days API
  slug: tachlestools-com-working-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tachlestools-com/openapi/tachlestools-com-working-days-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Business Days API (Tachles Tools) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Business Days API (Tachles Tools) exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Business Days API (Tachles Tools)
provider_slug: tachlestools-com
slug: tachlestools-com-agentic-access
source_filename: tachlestools-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/tachlestools-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/workday\n  method: get\n  operationId: addWorkdays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/networkdays\n  method: get\n  operationId: countWorkdays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/is-workday\n  method: get\n  operationId: isWorkday\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/holidays\n  method: get\n  operationId: listHolidays\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendars\n  method: get\n  operationId: listCalendars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/about\n  method: get\n  operationId: getAbout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId:\
  \ getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tachlestools-com/agentic-access/tachlestools-com-agentic-access.yml
summary_line: 8 operations
tags:
- Business Days
- Holiday Calendar
- Developer Tools
- Date Calculation
- Working Days
---
