---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: slashy-account-api-openapi.yml
  format: yaml
  label: Slashy Account API
  slug: slashy-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-account-api-openapi.yml
- filename: slashy-analytics-api-openapi.yml
  format: yaml
  label: Slashy Analytics API
  slug: slashy-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-analytics-api-openapi.yml
- filename: slashy-calendar-api-openapi.yml
  format: yaml
  label: Slashy Calendar API
  slug: slashy-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-calendar-api-openapi.yml
- filename: slashy-directory-api-openapi.yml
  format: yaml
  label: Slashy Directory API
  slug: slashy-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-directory-api-openapi.yml
- filename: slashy-exports-api-openapi.yml
  format: yaml
  label: Slashy Exports API
  slug: slashy-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-exports-api-openapi.yml
- filename: slashy-mail-api-openapi.yml
  format: yaml
  label: Slashy Mail API
  slug: slashy-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-mail-api-openapi.yml
consequence_counts:
  read: 12
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Slashy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Slashy exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Slashy
provider_slug: slashy
slug: slashy-agentic-access
source_filename: slashy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/slashy-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/org-chart\n  method: get\n  operationId: getOrgChart\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{email}\n  method: patch\n  operationId: updateMemberReporting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes\n  method: get\n  operationId: listInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads\n  method: get\n  operationId: listThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{inbox_id}/{thread_id}\n  method: get\n  operationId:\
  \ getThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar/events\n  method: get\n  operationId: listCalendarEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/team\n  method: get\n  operationId: getTeamAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exports\n  method: get\n  operationId: listExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{export_id}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attachments/{inbox_id}/{message_id}/{attachment_id}\n  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slashy/agentic-access/slashy-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Company
- Email
- Artificial Intelligence
- Productivity
- Calendar
- Scheduling
- Model Context Protocol
- Y Combinator
---
