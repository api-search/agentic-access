---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 11
api_specs:
- filename: eventship-com-attendees-api-openapi.yml
  format: yaml
  label: Eventship Attendees API
  slug: eventship-com-attendees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-attendees-api-openapi.yml
- filename: eventship-com-broadcast-api-openapi.yml
  format: yaml
  label: Eventship Broadcast API
  slug: eventship-com-broadcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-broadcast-api-openapi.yml
- filename: eventship-com-events-api-openapi.yml
  format: yaml
  label: Eventship Events API
  slug: eventship-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-events-api-openapi.yml
- filename: eventship-com-hubs-api-openapi.yml
  format: yaml
  label: Eventship Hubs API
  slug: eventship-com-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-hubs-api-openapi.yml
- filename: eventship-com-questions-api-openapi.yml
  format: yaml
  label: Eventship Questions API
  slug: eventship-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-questions-api-openapi.yml
- filename: eventship-com-registration-api-openapi.yml
  format: yaml
  label: Eventship Registration API
  slug: eventship-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-registration-api-openapi.yml
- filename: eventship-com-speakers-api-openapi.yml
  format: yaml
  label: Eventship Speakers API
  slug: eventship-com-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-speakers-api-openapi.yml
- filename: eventship-com-ticket-types-api-openapi.yml
  format: yaml
  label: Eventship Ticket Types API
  slug: eventship-com-ticket-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-ticket-types-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Eventship Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events/{event_slug}/broadcast
operation_count: 27
overview: 'Eventship exposes 27 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Eventship
provider_slug: eventship-com
slug: eventship-com-agentic-access
source_filename: eventship-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/eventship-com-attendees-api-openapi.yml, openapi/eventship-com-broadcast-api-openapi.yml,\n  openapi/eventship-com-events-api-openapi.yml, openapi/eventship-com-hubs-api-openapi.yml,\n  openapi/eventship-com-questions-api-openapi.yml, openapi/eventship-com-registration-api-openapi.yml,\n  openapi/eventship-com-speakers-api-openapi.yml, openapi/eventship-com-ticket-types-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 11\n    acting: 16\n  by_consequence:\n    read: 11\n    physical: 1\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/events/{event_slug}/attendees\n  method: get\n  operationId: list_attendees_v1_events__event_slug__attendees_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/broadcast\n  method: post\n  operationId: send_broadcast_v1_events__event_slug__broadcast_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/broadcast/count\n  method: post\n  operationId: preview_broadcast_count_v1_events__event_slug__broadcast_count_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: create_event_v1_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}\n  method: get\n  operationId: get_event_v1_events__event_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}\n  method: patch\n  operationId: update_event_v1_events__event_slug__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/import\n  method: post\n  operationId: import_event_from_url_v1_events_import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hubs\n  method: get\n  operationId: list_hubs_v1_hubs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hubs/{hub_slug}/events\n  method: get\n  operationId: get_hub_agenda_v1_hubs__hub_slug__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hubs/{hub_slug}/events\n\
  \  method: post\n  operationId: add_event_to_hub_agenda_v1_hubs__hub_slug__events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hubs/{hub_slug}/events/{child_event_slug}\n  method: delete\n  operationId: remove_event_from_hub_agenda_v1_hubs__hub_slug__events__child_event_slug__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/questions\n  method: get\n  operationId: list_questions_v1_events__event_slug__questions_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/questions\n  method: post\n  operationId: create_question_v1_events__event_slug__questions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/question-insights\n  method: get\n  operationId: get_question_insights_v1_events__event_slug__question_insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/questions/{question_id}\n  method: patch\n  operationId: update_question_v1_events__event_slug__questions__question_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/questions/{question_id}\n  method: delete\n  operationId: delete_question_v1_events__event_slug__questions__question_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/register\n  method: post\n  operationId: register_attendee_v1_events__event_slug__register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speakers/search\n  method: get\n  operationId: search_speakers_v1_speakers_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/speakers\n  method: get\n  operationId: list_event_speakers_v1_events__event_slug__speakers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/speakers\n  method: post\n  operationId: add_event_speaker_v1_events__event_slug__speakers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/speakers/{appearance_id}\n\
  \  method: patch\n  operationId: update_event_speaker_v1_events__event_slug__speakers__appearance_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/speakers/{appearance_id}\n  method: delete\n  operationId: delete_event_speaker_v1_events__event_slug__speakers__appearance_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/ticket-types\n  method: get\n  operationId: list_ticket_types_v1_events__event_slug__ticket_types_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_slug}/ticket-types\n  method: post\n  operationId: create_ticket_type_v1_events__event_slug__ticket_types_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/ticket-types/{ticket_type_id}\n  method: patch\n  operationId: update_ticket_type_v1_events__event_slug__ticket_types__ticket_type_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_slug}/ticket-types/{ticket_type_id}\n\
  \  method: delete\n  operationId: delete_ticket_type_v1_events__event_slug__ticket_types__ticket_type_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/eventship-com/agentic-access/eventship-com-agentic-access.yml
summary_line: 27 operations · 16 acting
tags:
- Event
- Attendees
- Ticketing
- Event Management
---
