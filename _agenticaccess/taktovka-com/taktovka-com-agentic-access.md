---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: taktovka-com-absences-api-openapi.yml
  format: yaml
  label: Taktovka Absences API
  slug: taktovka-com-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-absences-api-openapi.yml
- filename: taktovka-com-attendance-api-openapi.yml
  format: yaml
  label: Taktovka Attendance API
  slug: taktovka-com-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-attendance-api-openapi.yml
- filename: taktovka-com-company-api-openapi.yml
  format: yaml
  label: Taktovka Company API
  slug: taktovka-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-company-api-openapi.yml
- filename: taktovka-com-meta-api-openapi.yml
  format: yaml
  label: Taktovka Meta API
  slug: taktovka-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-meta-api-openapi.yml
- filename: taktovka-com-people-api-openapi.yml
  format: yaml
  label: Taktovka People API
  slug: taktovka-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-people-api-openapi.yml
- filename: taktovka-com-schedules-api-openapi.yml
  format: yaml
  label: Taktovka Schedules API
  slug: taktovka-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taktovka-com/openapi/taktovka-com-schedules-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Taktovka Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Taktovka exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Taktovka
provider_slug: taktovka-com
slug: taktovka-com-agentic-access
source_filename: taktovka-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/taktovka-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: getLocations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions\n  method: get\n  operationId: getPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employees\n  method: get\n  operationId: getEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employees/{id}\n  method: get\n  operationId: getEmployee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules\n  method: get\n  operationId: getSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schedules/{schedule_id}\n  method: get\n\
  \  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shifts\n  method: get\n  operationId: getShifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hours\n  method: get\n  operationId: getHours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-entries\n  method: get\n  operationId: getTimeEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /absences\n  method: get\n  operationId: getAbsences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /leave-balances\n  method: get\n  operationId: getLeaveBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/taktovka-com/agentic-access/taktovka-com-agentic-access.yml
summary_line: 13 operations
tags:
- Company
---
