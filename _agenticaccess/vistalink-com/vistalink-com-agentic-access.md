---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: vistalink-com-account-api-openapi.yml
  format: yaml
  label: VistaLink Account API
  slug: vistalink-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-account-api-openapi.yml
- filename: vistalink-com-guests-api-openapi.yml
  format: yaml
  label: VistaLink Guests API
  slug: vistalink-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-guests-api-openapi.yml
- filename: vistalink-com-hotels-api-openapi.yml
  format: yaml
  label: VistaLink Hotels API
  slug: vistalink-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-hotels-api-openapi.yml
- filename: vistalink-com-sessions-api-openapi.yml
  format: yaml
  label: VistaLink Sessions API
  slug: vistalink-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistalink-com/openapi/vistalink-com-sessions-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: VistaLink Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_prefix}
operation_count: 15
overview: 'VistaLink exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VistaLink
provider_slug: vistalink-com
slug: vistalink-com-agentic-access
source_filename: vistalink-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vistalink-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 7\n    connected: 8\n  by_consequence:\n    write: 6\n    read: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/chat\n  method: post\n  operationId: chat_v1_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/{hotel_id}\n  method: get\n  operationId: hotel_detail_v1_hotels__hotel_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guests\n  method: post\n  operationId: create_guest_v1_guests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guests/{guest_id}\n  method: get\n  operationId: get_guest_v1_guests__guest_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guests/{guest_id}\n\
  \  method: patch\n  operationId: update_guest_v1_guests__guest_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guests/{guest_id}\n  method: delete\n  operationId: delete_guest_v1_guests__guest_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}\n  method: get\n  operationId: get_session_v1_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n\
  \  method: get\n  operationId: list_keys_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_prefix}\n  method: delete\n  operationId: revoke_key_v1_keys__key_prefix__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/{key_prefix}\n\
  \  method: patch\n  operationId: update_key_v1_keys__key_prefix__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: get_account_v1_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoices\n  method: get\n  operationId: get_billing_invoices_v1_billing_invoices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vistalink-com/agentic-access/vistalink-com-agentic-access.yml
summary_line: 15 operations · 7 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Hospitality
- Travel
- Hotel Search
- Booking
---
