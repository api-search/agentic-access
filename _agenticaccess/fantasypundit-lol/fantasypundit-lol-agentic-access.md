---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: fantasypundit-lol-calendar-api-openapi.yml
  format: yaml
  label: Fantasy Pundit Calendar API
  slug: fantasypundit-lol-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasypundit-lol/openapi/fantasypundit-lol-calendar-api-openapi.yml
- filename: fantasypundit-lol-commentary-api-openapi.yml
  format: yaml
  label: Fantasy Pundit Commentary API
  slug: fantasypundit-lol-commentary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasypundit-lol/openapi/fantasypundit-lol-commentary-api-openapi.yml
- filename: fantasypundit-lol-status-api-openapi.yml
  format: yaml
  label: Fantasy Pundit Status API
  slug: fantasypundit-lol-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasypundit-lol/openapi/fantasypundit-lol-status-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fantasy Pundit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Fantasy Pundit exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fantasy Pundit
provider_slug: fantasypundit-lol
slug: fantasypundit-lol-agentic-access
source_filename: fantasypundit-lol-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fantasypundit-lol-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/capabilities\n  method: get\n  operationId: getProductCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fpl/status\n  method:\
  \ get\n  operationId: getFplStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/commentary\n  method: post\n  operationId: requestWeeklyCommentary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{jobId}\n  method: get\n  operationId: getCommentaryJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leagues/{seasonId}/{leagueId}/calendar.ics\n  method: get\n  operationId: getLeagueCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fantasypundit-lol/agentic-access/fantasypundit-lol-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Data
---
