---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: alerthub-io-event-api-openapi.yml
  format: yaml
  label: AlertHub Event API
  slug: alerthub-io-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-event-api-openapi.yml
- filename: alerthub-io-profiles-api-openapi.yml
  format: yaml
  label: AlertHub Profiles API
  slug: alerthub-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-profiles-api-openapi.yml
- filename: alerthub-io-schedule-api-openapi.yml
  format: yaml
  label: AlertHub Schedule API
  slug: alerthub-io-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alerthub-io/openapi/alerthub-io-schedule-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AlertHub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'AlertHub exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AlertHub
provider_slug: alerthub-io
slug: alerthub-io-agentic-access
source_filename: alerthub-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/alerthub-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /events\n  method: get\n  operationId: getEventsHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event/{id}\n  method: post\n  operationId: createEventHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event/{id}\n  method: get\n  operationId: getEventHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event/{id}\n  method: delete\n  operationId: deleteEventsHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedule/{id}\n  method: post\n  operationId: createScheduleHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /schedule/{id}\n  method: delete\n  operationId: cancelScheduleHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schedules\n  method: get\n  operationId: getSchedulesHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles\n  method: get\n  operationId: getProfilesHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alerthub-io/agentic-access/alerthub-io-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Alerting
- Notification
- DevOps
- Monitoring
- Webhook
- MCP
- Scheduling
---
