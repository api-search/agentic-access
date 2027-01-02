---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: viatovia-booking-api-api-openapi.yml
  format: yaml
  label: ViaToVia Booking API
  slug: viatovia-booking-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-booking-api-api-openapi.yml
- filename: viatovia-bookings-api-openapi.yml
  format: yaml
  label: ViaToVia Bookings API
  slug: viatovia-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-bookings-api-openapi.yml
- filename: viatovia-reference-data-api-openapi.yml
  format: yaml
  label: ViaToVia Reference data API
  slug: viatovia-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viatovia/openapi/viatovia-reference-data-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ViaToVia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'ViaToVia exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ViaToVia
provider_slug: viatovia
slug: viatovia-agentic-access
source_filename: viatovia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/booking-openapi.json, openapi/fleet-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /booking-api/search\n  method: post\n  operationId: bookingApi.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking-api/booking\n  method: post\n  operationId: bookingApi.createBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-api/booking\n  method: get\n  operationId: bookingApi.bookingInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking-api/booking\n  method: delete\n  operationId: bookingApi.cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking-api/cancellation-reasons\n  method: get\n  operationId: bookingApi.cancellationReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/bookings\n\
  \  method: get\n  operationId: fleetBooking.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/bookings/{reservationNo}\n  method: get\n  operationId: fleetBooking.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/bookings/{reservationNo}/driver\n  method: put\n  operationId: fleetBooking.assignDriver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet-api/bookings/{reservationNo}/cancel\n  method: post\n  operationId: fleetBooking.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet-api/reference/segments\n  method: get\n  operationId: fleetReference.segments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/reference/vehicle-types\n  method: get\n  operationId: fleetReference.vehicleTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/reference/service-attributes\n  method: get\n  operationId: fleetReference.serviceAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet-api/reference/cancellation-reasons\n\
  \  method: get\n  operationId: fleetReference.cancellationReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/viatovia/agentic-access/viatovia-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Transportation
- Marketplace
- Travel
- Booking
---
