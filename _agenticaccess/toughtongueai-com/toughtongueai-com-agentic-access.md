---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 14
api_specs:
- filename: toughtongueai-com-public-api-openapi.yml
  format: yaml
  label: Tough Tongue AI Public API
  slug: toughtongueai-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toughtongueai-com/openapi/toughtongueai-com-public-api-openapi.yml
- filename: toughtongueai-com-public-v2-api-openapi.yml
  format: yaml
  label: Tough Tongue AI Public V2 API
  slug: toughtongueai-com-public-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toughtongueai-com/openapi/toughtongueai-com-public-v2-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tough Tongue AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/checkout-sessions
operation_count: 24
overview: 'Tough Tongue AI exposes 24 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tough Tongue AI
provider_slug: toughtongueai-com
slug: toughtongueai-com-agentic-access
source_filename: toughtongueai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/toughtongueai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 10\n    connected: 14\n  by_consequence:\n    write: 9\n    read: 14\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/test\n  method: post\n  operationId: test_api_token_api_public_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/balance\n  method: get\n  operationId: get_balance_api_public_balance_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/scenarios\n  method: get\n  operationId: list_scenarios_api_public_scenarios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/scenarios\n  method: post\n  operationId: create_scenario_api_public_scenarios_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/scenarios/{scenario_id}\n  method: get\n  operationId: get_scenario_by_id_api_public_scenarios__scenario_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/featured-scenarios\n  method: get\n  operationId: list_featured_scenarios_api_public_featured_scenarios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/sessions\n  method: get\n  operationId: list_sessions_api_public_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/sessions/{session_id}\n  method: get\n  operationId: get_session_by_id_api_public_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/sessions/analyze\n  method: post\n  operationId: analyze_session_fg_api_public_sessions_analyze_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/collections/{collection_id}\n  method: get\n  operationId: get_collection_details_api_public_collections__collection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/collections\n  method: get\n  operationId: list_collections_api_public_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/scenario-access-token\n  method: post\n  operationId: createSAT_api_public_scenario_access_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/purchases\n  method: get\n  operationId: list_purchases_api_public_purchases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/subscriptions\n  method: get\n  operationId: list_subscriptions_api_public_subscriptions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/checkout-sessions\n  method: post\n  operationId: create_checkout_session_api_public_checkout_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v2/meeting-bots\n  method: post\n  operationId: schedule_meeting_bot_api_public_v2_meeting_bots_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v2/meeting-bots\n  method: get\n  operationId: list_meeting_bots_api_public_v2_meeting_bots_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v2/meeting-bots/{bot_id}\n  method: delete\n  operationId: delete_meeting_bot_api_public_v2_meeting_bots__bot_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v2/sip/calls\n  method: get\n  operationId: list_sip_calls_api_public_v2_sip_calls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v2/sip/calls/{call_id}\n  method: delete\n  operationId: delete_sip_call_api_public_v2_sip_calls__call_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v2/sessions\n  method: get\n  operationId: list_sessions_api_public_v2_sessions_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v2/analytics\n  method: get\n  operationId: get_analytics_api_public_v2_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v2/sip/call\n  method: post\n  operationId: initiate_sip_call_api_public_v2_sip_call_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v2/sip/batch\n  method: post\n  operationId: create_sip_batch_api_public_v2_sip_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/toughtongueai-com/agentic-access/toughtongueai-com-agentic-access.yml
summary_line: 24 operations · 10 acting
tags:
- Artificial Intelligence
- Sales
- Hiring
- Training
- Customer Service
- Education
---
