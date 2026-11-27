---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: mumo-chat-account-api-openapi.yml
  format: yaml
  label: mumo Account API
  slug: mumo-chat-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mumo-chat/openapi/mumo-chat-account-api-openapi.yml
- filename: mumo-chat-deliberations-api-openapi.yml
  format: yaml
  label: mumo Deliberations API
  slug: mumo-chat-deliberations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mumo-chat/openapi/mumo-chat-deliberations-api-openapi.yml
- filename: mumo-chat-sessions-api-openapi.yml
  format: yaml
  label: mumo Sessions API
  slug: mumo-chat-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mumo-chat/openapi/mumo-chat-sessions-api-openapi.yml
- filename: mumo-chat-system-api-openapi.yml
  format: yaml
  label: mumo System API
  slug: mumo-chat-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mumo-chat/openapi/mumo-chat-system-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mumo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'mumo exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mumo
provider_slug: mumo-chat
slug: mumo-chat-agentic-access
source_filename: mumo-chat-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mumo-chat-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 3\n    connected: 8\n  by_consequence:\n    write: 3\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/deliberation\n  method: post\n  operationId: createDeliberation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions/{id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions/{id}/rounds\n  method: post\n  operationId: appendRound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions/{id}/rounds\n  method: get\n  operationId: listRounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions/{id}/share\n  method: post\n  operationId: shareSession\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions/{id}/progress\n  method: get\n  operationId: getRoundProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credit\n  method: get\n  operationId: getCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/defaults\n  method: get\n  operationId: getDefaults\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mumo-chat/agentic-access/mumo-chat-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Artificial Intelligence
- Chatbots
- Multi-Model
- Collaboration
- OpenAI
---
