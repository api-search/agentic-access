---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: risecal-io-calendars-api-openapi.yml
  format: yaml
  label: RiseCal Calendars API
  slug: risecal-io-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-calendars-api-openapi.yml
- filename: risecal-io-events-api-openapi.yml
  format: yaml
  label: RiseCal Events API
  slug: risecal-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-events-api-openapi.yml
- filename: risecal-io-public-api-openapi.yml
  format: yaml
  label: RiseCal Public API
  slug: risecal-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-public-api-openapi.yml
- filename: risecal-io-submissions-api-openapi.yml
  format: yaml
  label: RiseCal Submissions API
  slug: risecal-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/risecal-io/openapi/risecal-io-submissions-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RiseCal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'RiseCal exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RiseCal
provider_slug: risecal-io
slug: risecal-io-agentic-access
source_filename: risecal-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/risecal-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 3\n    acting: 5\n  by_consequence:\n    read: 3\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/calendars/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calendars/{slug}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calendars/{slug}/events\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calendars/{slug}/events/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calendars/{slug}/events/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calendars\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/calendars\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calendars/{slug}/submissions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/risecal-io/agentic-access/risecal-io-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Calendar
- API
- EventManagement
- Community
- SaaS
---
