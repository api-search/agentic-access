---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: murmle-io-public-api-api-openapi.yml
  format: yaml
  label: Murmle public API
  slug: murmle-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murmle-io/openapi/murmle-io-public-api-api-openapi.yml
consequence_counts:
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Murmle Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Murmle exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Murmle
provider_slug: murmle-io
slug: murmle-io-agentic-access
source_filename: murmle-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/murmle-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/activities\n  method: get\n  operationId: list_activities_api_public_v1_activities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/activities/{activity_id}\n  method: get\n  operationId: get_activity_api_public_v1_activities__activity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/integrations\n  method: post\n  operationId: register_integration_api_public_v1_integrations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/integrations/{integration_id}\n  method: get\n  operationId: get_registered_integration_api_public_v1_integrations__integration_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/integrations/{integration_id}/outcomes\n  method: get\n  operationId: pull_outcomes_api_public_v1_integrations__integration_id__outcomes_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/integrations/{integration_id}/signing-secret\n  method: post\n  operationId: collect_signing_secret_api_public_v1_integrations__integration_id__signing_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/ping\n  method: get\n  operationId: ping_api_public_v1_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sessions\n  method: get\n  operationId: list_sessions_api_public_v1_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/public/v1/sessions\n  method: post\n  operationId: create_session_api_public_v1_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/sessions/{session_id}\n  method: get\n  operationId: get_session_api_public_v1_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sessions/{session_id}/export\n  method: get\n  operationId: export_session_api_public_v1_sessions__session_id__export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sessions/{session_id}/overview\n\
  \  method: get\n  operationId: session_overview_api_public_v1_sessions__session_id__overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sessions/{session_id}/results\n  method: get\n  operationId: session_results_api_public_v1_sessions__session_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/sessions/{session_id}/transition\n  method: post\n  operationId: transition_api_public_v1_sessions__session_id__transition_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/murmle-io/agentic-access/murmle-io-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Company
- Audience Engagement
- Live Polling
- Quizzes
- Surveys
- Q&A
- Events
- Education
- MCP
---
