---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 10
api_specs:
- filename: hotelumo-com-availability-api-openapi.yml
  format: yaml
  label: Hotelumo Availability API
  slug: hotelumo-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-availability-api-openapi.yml
- filename: hotelumo-com-daily-rates-api-openapi.yml
  format: yaml
  label: Hotelumo Daily rates API
  slug: hotelumo-com-daily-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-daily-rates-api-openapi.yml
- filename: hotelumo-com-guests-api-openapi.yml
  format: yaml
  label: Hotelumo Guests API
  slug: hotelumo-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-guests-api-openapi.yml
- filename: hotelumo-com-rate-plans-api-openapi.yml
  format: yaml
  label: Hotelumo Rate plans API
  slug: hotelumo-com-rate-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-rate-plans-api-openapi.yml
- filename: hotelumo-com-reservations-api-openapi.yml
  format: yaml
  label: Hotelumo Reservations API
  slug: hotelumo-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-reservations-api-openapi.yml
- filename: hotelumo-com-room-types-api-openapi.yml
  format: yaml
  label: Hotelumo Room types API
  slug: hotelumo-com-room-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-room-types-api-openapi.yml
- filename: hotelumo-com-rooms-api-openapi.yml
  format: yaml
  label: Hotelumo Rooms API
  slug: hotelumo-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-rooms-api-openapi.yml
- filename: hotelumo-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Hotelumo Webhook subscriptions API
  slug: hotelumo-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-webhook-subscriptions-api-openapi.yml
consequence_counts:
  read: 10
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hotelumo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Hotelumo exposes 25 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hotelumo
provider_slug: hotelumo-com
slug: hotelumo-com-agentic-access
source_filename: hotelumo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hotelumo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 10\n    acting: 15\n  by_consequence:\n    read: 10\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/hotels/{hotelId}/availability\n  method: get\n  operationId: getApiHotelsHotelIdAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hotels/{hotelId}/book-reservation\n  method: post\n  operationId: postApiHotelsHotelIdBookReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dailyRates\n  method: get\n  operationId: getApiDailyRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dailyRates\n  method: post\n  operationId: postApiDailyRates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/guests\n  method: get\n  operationId: getApiGuests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guests\n  method: post\n\
  \  operationId: postApiGuests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/guests/{guestId}\n  method: get\n  operationId: getApiGuestsGuestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guests/{guestId}\n  method: put\n  operationId: putApiGuestsGuestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/guests/{guestId}\n  method: delete\n  operationId: deleteApiGuestsGuestId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ratePlans\n  method: get\n  operationId: getApiRatePlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ratePlans\n  method: post\n  operationId: postApiRatePlans\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reservations\n  method: get\n  operationId: getApiReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reservations\n  method: post\n  operationId: postApiReservations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reservations/{reservationId}\n  method: get\n  operationId: getApiReservationsReservationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reservations/{reservationId}\n  method: put\n  operationId: putApiReservationsReservationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/reservations/{reservationId}\n  method: delete\n  operationId: deleteApiReservationsReservationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reservations/{reservationId}/approve\n  method: post\n  operationId: postApiReservationsReservationIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/rooms\n  method: get\n  operationId: getApiRooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/rooms\n  method: post\n  operationId: postApiRooms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/roomTypes\n  method: get\n  operationId: getApiRoomTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/roomTypes\n  method: post\n  operationId: postApiRoomTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions\n  method: get\n \
  \ operationId: getApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: post\n  operationId: postApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: put\n  operationId: putApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n\
  \  method: delete\n  operationId: deleteApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hotelumo-com/agentic-access/hotelumo-com-agentic-access.yml
summary_line: 25 operations · 15 acting
tags:
- Hotel Management
- Hospitality
- Software-as-a-Service
- Reservations
- Guest Services
- Company
---
