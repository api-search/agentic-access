---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: itilite-authentication-api-openapi.yml
  format: yaml
  label: Itilite Authentication API
  slug: itilite-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-authentication-api-openapi.yml
- filename: itilite-booking-data-api-openapi.yml
  format: yaml
  label: Itilite Booking Data API
  slug: itilite-booking-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-booking-data-api-openapi.yml
- filename: itilite-itinerary-data-api-openapi.yml
  format: yaml
  label: Itilite Itinerary Data API
  slug: itilite-itinerary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-itinerary-data-api-openapi.yml
- filename: itilite-user-management-api-openapi.yml
  format: yaml
  label: Itilite User Management API
  slug: itilite-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itilite/openapi/itilite-user-management-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Itilite Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Itilite exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Itilite
provider_slug: itilite
slug: itilite-agentic-access
source_filename: itilite-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/itilite-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 4\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/client/token\n  method: post\n  operationId: login_for_access_token_v1_client_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user\n  method: post\n  operationId: create_user_v1_user_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/hris/public\n  method: post\n  operationId: manage_hris_v1_user_hris_public_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user/{user_id}\n  method: patch\n  operationId: update_user_v1_user__user_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/user/{user_id}\n  method: get\n  operationId: fetch_user_data_v1_user__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/booking\n  method: get\n  operationId: fetch_booking_data_v1_booking_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/itinerary\n  method: get\n  operationId: fetch_itinerary_data_v1_itinerary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/itilite/agentic-access/itilite-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Company
- Travel
- Expenses
- Corporate
- Software-as-a-Service
---
