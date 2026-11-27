---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 1
api_specs:
- filename: callchatsyn-com-answer-api-openapi.yml
  format: yaml
  label: CallChatSyn Answer API
  slug: callchatsyn-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-answer-api-openapi.yml
- filename: callchatsyn-com-bookings-api-openapi.yml
  format: yaml
  label: CallChatSyn Bookings API
  slug: callchatsyn-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-bookings-api-openapi.yml
- filename: callchatsyn-com-slots-api-openapi.yml
  format: yaml
  label: CallChatSyn Slots API
  slug: callchatsyn-com-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-slots-api-openapi.yml
consequence_counts:
  read: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CallChatSyn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'CallChatSyn exposes 4 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CallChatSyn
provider_slug: callchatsyn-com
slug: callchatsyn-com-agentic-access
source_filename: callchatsyn-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/callchatsyn-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 3\n    connected: 1\n  by_consequence:\n    write: 3\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/answer\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/slots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bookings/{id}\n  method: delete\n  operationId: cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/callchatsyn-com/agentic-access/callchatsyn-com-agentic-access.yml
summary_line: 4 operations · 3 acting
tags:
- Company
- AI Receptionist
- Answering Service
- Voice AI
- Appointment Booking
- Chatbots
- WhatsApp
- Small Business
- MCP
---
