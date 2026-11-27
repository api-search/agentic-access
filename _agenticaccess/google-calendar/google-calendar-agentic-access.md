---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 8
api_specs:
- filename: google-calendar-calendars-api-openapi.yml
  format: yaml
  label: Google Calendar Calendars API
  slug: google-calendar-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-calendars-api-openapi.yml
- filename: google-calendar-colors-api-openapi.yml
  format: yaml
  label: Google Calendar Colors API
  slug: google-calendar-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-colors-api-openapi.yml
- filename: google-calendar-acl-api-openapi.yml
  format: yaml
  label: Google Calendar Acl API
  slug: google-calendar-acl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-acl-api-openapi.yml
- filename: google-calendar-channels-api-openapi.yml
  format: yaml
  label: Google Calendar Channels API
  slug: google-calendar-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-channels-api-openapi.yml
- filename: google-calendar-events-api-openapi.yml
  format: yaml
  label: Google Calendar Events API
  slug: google-calendar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-events-api-openapi.yml
- filename: google-calendar-settings-api-openapi.yml
  format: yaml
  label: Google Calendar Settings API
  slug: google-calendar-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-settings-api-openapi.yml
- filename: google-calendar-calendar-list-api-openapi.yml
  format: yaml
  label: Google Calendar Calendar Calendar List API
  slug: google-calendar-calendar-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-calendar-list-api-openapi.yml
- filename: google-calendar-freebusy-api-openapi.yml
  format: yaml
  label: Google Calendar Calendar Freebusy API
  slug: google-calendar-freebusy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-calendar/openapi/google-calendar-freebusy-api-openapi.yml
consequence_counts:
  read: 8
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Calendar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Google Calendar exposes 18 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Calendar
provider_slug: google-calendar
slug: google-calendar-agentic-access
source_filename: google-calendar-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/google-calendar-calendars-api-openapi.yml, openapi/google-calendar-colors-api-openapi.yml,\n  openapi/_superseded/google-calendar-free-busy-api-openapi.yml, openapi/_superseded/google-calendar-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 10\n    connected: 8\n  by_consequence:\n    write: 10\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /calendars\n  method: post\n  operationId: createCalendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}\n  method: get\n  operationId: getCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars/{calendarId}\n  method: put\n  operationId: updateCalendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}\n  method: delete\n  operationId: deleteCalendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /calendars/{calendarId}/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars/{calendarId}/events\n  method: post\n  operationId: createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}/events/{eventId}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars/{calendarId}/events/{eventId}\n  method: put\n  operationId: updateEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}/events/{eventId}\n  method: patch\n  operationId: patchEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}/events/{eventId}\n  method: delete\n  operationId: deleteEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}/events/quickAdd\n  method: post\n  operationId:\
  \ quickAddEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendars/{calendarId}/acl\n  method: get\n  operationId: listAcl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendars/{calendarId}/acl\n  method: post\n  operationId: insertAcl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /colors\n  method: get\n  operationId: getColors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /freeBusy\n  method: post\n  operationId: queryFreeBusy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me/calendarList\n  method: get\n  operationId: listCalendarList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me/calendarList\n  method: post\n  operationId: insertCalendarList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me/settings\n  method: get\n  operationId: listSettings\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-calendar/agentic-access/google-calendar-agentic-access.yml
summary_line: 18 operations · 10 acting
tags:
- Availability
- Calendar
- Event
- Google
- Google Workspace
- Scheduling
---
