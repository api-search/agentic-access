---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 14
api_specs:
- filename: watchgoose-com-management-api-v3-api-openapi.yml
  format: yaml
  label: Watchgoose Management API v3 API
  slug: watchgoose-com-management-api-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-management-api-v3-api-openapi.yml
- filename: watchgoose-com-pinging-api-api-openapi.yml
  format: yaml
  label: Watchgoose Pinging API
  slug: watchgoose-com-pinging-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-pinging-api-api-openapi.yml
consequence_counts:
  read: 14
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Watchgoose Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Watchgoose exposes 22 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Watchgoose
provider_slug: watchgoose-com
slug: watchgoose-com-agentic-access
source_filename: watchgoose-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/watchgoose-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 14\n    acting: 8\n  by_consequence:\n    read: 14\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v3/checks/\n  method: get\n  operationId: listChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/checks/\n  method: post\n  operationId: createCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/checks/{identifier}\n  method: get\n  operationId: getCheckByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/checks/{identifier}\n  method: post\n  operationId: updateCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/checks/{identifier}\n  method: delete\n  operationId: deleteCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v3/checks/{uuid}/pause\n  method: post\n  operationId: pauseCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/checks/{uuid}/resume\n  method: post\n  operationId: resumeCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/checks/{uuid}/pings/\n  method: get\n  operationId: listPings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/checks/{uuid}/pings/{n}/body\n\
  \  method: get\n  operationId: getPingBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/checks/{identifier}/flips/\n  method: get\n  operationId: listFlipsByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/channels/\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/badges/\n  method: get\n  operationId: listBadges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/status/\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{uuid}\n  method: head\n  operationId: pingUuidHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{uuid}\n  method: get\n  operationId: pingUuidGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{uuid}\n  method: post\n  operationId: pingUuidPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping/{identifier}/{action_or_slug}\n  method: head\n  operationId: pingUuidActionOrSlugHead\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{identifier}/{action_or_slug}\n  method: get\n  operationId: pingUuidActionOrSlugGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{identifier}/{action_or_slug}\n  method: post\n  operationId: pingUuidActionOrSlugPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping/{ping_key}/{slug}/{action}\n  method: head\n  operationId: pingSlugActionHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{ping_key}/{slug}/{action}\n  method: get\n\
  \  operationId: pingSlugActionGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping/{ping_key}/{slug}/{action}\n  method: post\n  operationId: pingSlugActionPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/watchgoose-com/agentic-access/watchgoose-com-agentic-access.yml
summary_line: 22 operations · 8 acting
tags:
- Cron Monitoring
- Backup Monitoring
- Scheduled Tasks
---
