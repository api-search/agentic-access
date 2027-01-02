---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 16
api_specs:
- filename: usecircles-app-connect-api-openapi.yml
  format: yaml
  label: Circles Connect API
  slug: usecircles-app-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-connect-api-openapi.yml
- filename: usecircles-app-media-api-openapi.yml
  format: yaml
  label: Circles Media API
  slug: usecircles-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-media-api-openapi.yml
- filename: usecircles-app-reads-api-openapi.yml
  format: yaml
  label: Circles Reads API
  slug: usecircles-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-reads-api-openapi.yml
- filename: usecircles-app-targets-api-openapi.yml
  format: yaml
  label: Circles Targets API
  slug: usecircles-app-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-targets-api-openapi.yml
- filename: usecircles-app-writes-api-openapi.yml
  format: yaml
  label: Circles Writes API
  slug: usecircles-app-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecircles-app/openapi/usecircles-app-writes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Circles Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/agent/chats/{chat_ref}/messages
operation_count: 21
overview: 'Circles exposes 21 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Circles
provider_slug: usecircles-app
slug: usecircles-app-agentic-access
source_filename: usecircles-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/usecircles-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 16\n    acting: 5\n  by_consequence:\n    read: 16\n    physical: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent/allowed_chats\n  method: get\n  operationId: allowed_chats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/activity\n  method: get\n  operationId: activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/agent/people\n  method: get\n  operationId: people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/catch_up\n  method: get\n  operationId: catch_up\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/documents\n  method: get\n  operationId: documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/group_members\n  method: get\n  operationId: group_members\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/get_media\n  method: post\n  operationId: get_media\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/invite_link\n  method: get\n  operationId: invite_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/recipients\n  method: get\n  operationId: find_recipient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/chats/{chat_ref}\n  method: get\n  operationId: chat_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/agent/messages/{message_ref}\n  method: get\n  operationId: message_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/chats/{chat_ref}/messages\n  method: post\n  operationId: send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/messages/{message_ref}/replies\n  method: post\n  operationId: reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/v1/agent/messages/{message_ref}/reactions\n  method: post\n  operationId: react\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/writes/{submission_ref}\n  method: get\n  operationId: write_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/link_code\n  method: post\n  operationId: link_code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connect/exchange\n\
  \  method: post\n  operationId: connect_exchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/media/{ref}/status\n  method: get\n  operationId: media_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/media/{ref}/content\n  method: get\n  operationId: media_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/media/{ref}/view\n  method: get\n  operationId: media_view\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/usecircles-app/agentic-access/usecircles-app-agentic-access.yml
summary_line: 21 operations · 5 acting
tags:
- WhatsApp
- Messaging
- AI Assistant
- MCP
- OAuth
- Chat
- Voice Transcription
- Personal Messaging
- Remote MCP Server
---
