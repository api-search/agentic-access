---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 17
api_specs:
- filename: anywhere-calendar-api-openapi.yml
  format: yaml
  label: Anywhere Calendar API
  slug: anywhere-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-calendar-api-openapi.yml
- filename: anywhere-chats-api-openapi.yml
  format: yaml
  label: Anywhere Chats API
  slug: anywhere-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-chats-api-openapi.yml
- filename: anywhere-friends-api-openapi.yml
  format: yaml
  label: Anywhere Friends API
  slug: anywhere-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-friends-api-openapi.yml
- filename: anywhere-history-api-openapi.yml
  format: yaml
  label: Anywhere History API
  slug: anywhere-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-history-api-openapi.yml
- filename: anywhere-location-api-openapi.yml
  format: yaml
  label: Anywhere Location API
  slug: anywhere-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-location-api-openapi.yml
- filename: anywhere-map-api-openapi.yml
  format: yaml
  label: Anywhere Map API
  slug: anywhere-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-map-api-openapi.yml
- filename: anywhere-person-api-openapi.yml
  format: yaml
  label: Anywhere Person API
  slug: anywhere-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-person-api-openapi.yml
- filename: anywhere-places-api-openapi.yml
  format: yaml
  label: Anywhere Places API
  slug: anywhere-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-places-api-openapi.yml
- filename: anywhere-tags-api-openapi.yml
  format: yaml
  label: Anywhere Tags API
  slug: anywhere-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-tags-api-openapi.yml
- filename: anywhere-watches-api-openapi.yml
  format: yaml
  label: Anywhere Watches API
  slug: anywhere-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-watches-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Anywhere Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /watches/{watch_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversations/{conversation_id}/messages
operation_count: 32
overview: 'Anywhere exposes 32 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 13 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anywhere
provider_slug: anywhere
slug: anywhere-agentic-access
source_filename: anywhere-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/anywhere-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 17\n    acting: 15\n  by_consequence:\n    read: 17\n    write: 13\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /polylines\n  method: get\n  operationId: list_polylines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polylines\n  method: post\n  operationId: add_polyline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polylines/{polyline_id}\n  method: get\n  operationId: get_polyline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polylines/{polyline_id}\n  method: patch\n  operationId: update_polyline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polylines/{polyline_id}\n  method: delete\n  operationId: remove_polyline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places\n  method: get\n  operationId: list_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /places\n  method: post\n  operationId: add_place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /places/{place_id}\n  method: get\n  operationId: get_place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /places/{place_id}\n  method: patch\n  operationId: update_place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /places/{place_id}\n  method: delete\n  operationId: remove_place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recommendations\n  method: post\n  operationId: recommend_places\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /places/{place_id}/visits\n  method: get\n  operationId: list_place_visits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visits\n  method: get\n  operationId: list_visits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /visits/{visit_id}\n  method: patch\n  operationId: correct_visit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trips\n  method: get\n  operationId: list_trips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: get_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /location\n  method: get\n  operationId: get_current_location\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/open\n  method: post\n  operationId: open_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /friends\n  method: get\n  operationId: list_friends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /calendar/events\n  method: get\n  operationId: list_calendar_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations\n  method: get\n  operationId: list_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversation_id}/messages\n  method: get\n  operationId: list_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversation_id}/messages\n  method: post\n  operationId: send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: list_tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: create_tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tag_id}\n  method: patch\n  operationId: update_tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tags/{tag_id}\n  method: delete\n  operationId: remove_tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches\n  method: get\n  operationId: list_watches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watches\n  method: post\n  operationId: create_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watches/{watch_id}\n  method: delete\n  operationId: delete_watch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /events\n  method: get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anywhere/agentic-access/anywhere-agentic-access.yml
summary_line: 32 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Maps
- Location Sharing
- AI Agents
- Consumer App
- Social
- Y Combinator
---
