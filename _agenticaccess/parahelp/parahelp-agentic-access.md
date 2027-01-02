---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: parahelp-support-api-api-openapi.yml
  format: yaml
  label: Parahelp Support API
  slug: parahelp-support-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parahelp/openapi/parahelp-support-api-api-openapi.yml
consequence_counts:
  physical: 3
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Parahelp Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/support/events/api/data
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/support/events/api/session-updated
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/support/postmark/reply
operation_count: 6
overview: 'Parahelp exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parahelp
provider_slug: parahelp
slug: parahelp-agentic-access
source_filename: parahelp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/parahelp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    physical: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v0/support/events/api/data\n  method: post\n  operationId: create_data_event_api_v0_support_events_api_data_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/support/events/api/session-updated\n\
  \  method: post\n  operationId: create_session_updated_event_api_v0_support_events_api_session_updated_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/support/events\n  method: get\n  operationId: list_events_api_v0_support_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/support/sessions\n  method: get\n  operationId: list_sessions_api_v0_support_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/support/agent-profiles\n  method: get\n  operationId:\
  \ list_agent_profiles_api_v0_support_agent_profiles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/support/postmark/reply\n  method: post\n  operationId: send_email_reply_api_v0_support_postmark_reply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/parahelp/agentic-access/parahelp-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Customer Service
- AI Agents
- Help Desk
- Ticketing
- MCP
- Automation
---
