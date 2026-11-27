---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: karumi-analytics-api-openapi.yml
  format: yaml
  label: Karumi Analytics API
  slug: karumi-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karumi/openapi/karumi-analytics-api-openapi.yml
- filename: karumi-sessions-api-openapi.yml
  format: yaml
  label: Karumi Sessions API
  slug: karumi-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karumi/openapi/karumi-sessions-api-openapi.yml
- filename: karumi-targets-api-openapi.yml
  format: yaml
  label: Karumi Targets API
  slug: karumi-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karumi/openapi/karumi-targets-api-openapi.yml
- filename: karumi-chat-onboarding-api-openapi.yml
  format: yaml
  label: Karumi Chat onboarding API
  slug: karumi-chat-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karumi/openapi/karumi-chat-onboarding-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Karumi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Karumi exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Karumi
provider_slug: karumi
slug: karumi-agentic-access
source_filename: karumi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/karumi-analytics-api-openapi.yml, openapi/karumi-chat-onboarding-api-openapi.yml,\n  openapi/karumi-sessions-api-openapi.yml, openapi/karumi-targets-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics\n  method: get\n  operationId: get_analytics_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/timeline\n  method: get\n  operationId: get_analytics_timeline_analytics_timeline_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/onboarding/identity-token\n  method: post\n  operationId: create_chat_identity_token_chat_onboarding_identity_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/onboarding/events\n  method: post\n  operationId: record_host_onboarding_event_chat_onboarding_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId:\
  \ list_sessions_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/meeting-events\n  method: get\n  operationId: list_meeting_events_sessions_meeting_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}\n  method: get\n  operationId: get_session_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}/insights\n  method: get\n  operationId: get_session_insights_sessions__session_id__insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}/recording\n \
  \ method: get\n  operationId: download_session_recording_sessions__session_id__recording_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets\n  method: get\n  operationId: list_targets_targets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{target_id}\n  method: get\n  operationId: get_target_targets__target_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/karumi/agentic-access/karumi-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- AI Agents
- Product Demos
- Sales Enablement
- Go-To-Market
- Software-as-a-Service
- Conversational AI
- Video
- Y Combinator
- MCP
- Agent-Native
- Analytics
- Conversation Intelligence
---
