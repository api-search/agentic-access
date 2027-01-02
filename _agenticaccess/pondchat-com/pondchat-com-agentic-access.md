---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: pondchat-com-health-api-openapi.yml
  format: yaml
  label: Pondchat Health API
  slug: pondchat-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-health-api-openapi.yml
- filename: pondchat-com-room-api-openapi.yml
  format: yaml
  label: Pondchat Room API
  slug: pondchat-com-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-room-api-openapi.yml
- filename: pondchat-com-telegram-api-openapi.yml
  format: yaml
  label: Pondchat Telegram API
  slug: pondchat-com-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pondchat-com/openapi/pondchat-com-telegram-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pondchat Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Pondchat exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pondchat
provider_slug: pondchat-com
slug: pondchat-com-agentic-access
source_filename: pondchat-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pondchat-com-signaling-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/room/{roomId}\n  method: get\n  operationId: connectSignaling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/room/{roomId}/signal\n  method: post\n  operationId: httpBackupSignaling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/room/{roomId}/state\n  method: get\n  operationId: roomState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/telegram/webhook\n  method: post\n  operationId: telegramWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pondchat-com/agentic-access/pondchat-com-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- Chat
- Privacy
- P2P
- Video
---
