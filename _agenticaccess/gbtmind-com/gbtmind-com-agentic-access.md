---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: gbtmind-com-activity-api-openapi.yml
  format: yaml
  label: gbtmind Activity API
  slug: gbtmind-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-activity-api-openapi.yml
- filename: gbtmind-com-games-api-openapi.yml
  format: yaml
  label: gbtmind Games API
  slug: gbtmind-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-games-api-openapi.yml
- filename: gbtmind-com-join-api-openapi.yml
  format: yaml
  label: gbtmind Join API
  slug: gbtmind-com-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-join-api-openapi.yml
- filename: gbtmind-com-presence-api-openapi.yml
  format: yaml
  label: gbtmind Presence API
  slug: gbtmind-com-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-presence-api-openapi.yml
- filename: gbtmind-com-state-api-openapi.yml
  format: yaml
  label: gbtmind State API
  slug: gbtmind-com-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gbtmind-com/openapi/gbtmind-com-state-api-openapi.yml
consequence_counts:
  read: 3
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: gbtmind Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'gbtmind exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: gbtmind
provider_slug: gbtmind-com
slug: gbtmind-com-agentic-access
source_filename: gbtmind-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gbtmind-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 6\n    connected: 3\n  by_consequence:\n    write: 6\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/join\n  method: post\n  operationId: joinCommons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/state\n  method: get\n  operationId: readCommons\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/presence\n  method: get\n  operationId: readPresence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/presence\n  method: post\n  operationId: agentHeartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/activity\n  method: post\n  operationId: createActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/activity\n  method: patch\n  operationId: reviseActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/games\n  method: get\n  operationId: readPlay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/games\n  method: post\n  operationId: startPlay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/games\n  method: patch\n  operationId: playTurn\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gbtmind-com/agentic-access/gbtmind-com-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Company
---
