---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 17
api_specs:
- filename: gaplessly-com-agent-mcp-api-openapi.yml
  format: yaml
  label: Gaplessly Agent (MCP) API
  slug: gaplessly-com-agent-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-agent-mcp-api-openapi.yml
- filename: gaplessly-com-appointments-engine-api-openapi.yml
  format: yaml
  label: Gaplessly Appointments engine API
  slug: gaplessly-com-appointments-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-appointments-engine-api-openapi.yml
- filename: gaplessly-com-guest-self-service-api-openapi.yml
  format: yaml
  label: Gaplessly Guest self-service API
  slug: gaplessly-com-guest-self-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-guest-self-service-api-openapi.yml
- filename: gaplessly-com-hospitality-engine-api-openapi.yml
  format: yaml
  label: Gaplessly Hospitality engine API
  slug: gaplessly-com-hospitality-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-hospitality-engine-api-openapi.yml
- filename: gaplessly-com-public-booking-appointments-api-openapi.yml
  format: yaml
  label: Gaplessly Public booking (appointments) API
  slug: gaplessly-com-public-booking-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-public-booking-appointments-api-openapi.yml
- filename: gaplessly-com-public-booking-hospitality-api-openapi.yml
  format: yaml
  label: Gaplessly Public booking (hospitality) API
  slug: gaplessly-com-public-booking-hospitality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-public-booking-hospitality-api-openapi.yml
- filename: gaplessly-com-shared-api-openapi.yml
  format: yaml
  label: Gaplessly Shared API
  slug: gaplessly-com-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaplessly-com/openapi/gaplessly-com-shared-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gaplessly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/book/{slug}/enquiries
operation_count: 43
overview: 'Gaplessly exposes 43 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 25 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gaplessly
provider_slug: gaplessly-com
slug: gaplessly-com-agentic-access
source_filename: gaplessly-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gaplessly-com-agent-mcp-api-openapi.yml, openapi/gaplessly-com-appointments-engine-api-openapi.yml,\n  openapi/gaplessly-com-guest-self-service-api-openapi.yml, openapi/gaplessly-com-hospitality-engine-api-openapi.yml,\n  openapi/gaplessly-com-public-booking-appointments-api-openapi.yml, openapi/gaplessly-com-public-booking-hospitality-api-openapi.yml,\n  openapi/gaplessly-com-shared-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 26\n    connected: 17\n  by_consequence:\n    write: 25\n    read: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: post\n  operationId: callBookingMcp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/appointments\n  method: get\n  operationId: listAppointmentsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - appointments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/appointments\n  method: post\n  operationId: createAppointmentV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - appointments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/services\n  method: get\n  operationId: listServicesV1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - services:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers\n  method: get\n  operationId: listProvidersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - providers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/appointments/{id}\n  method: patch\n  operationId: updateAppointmentV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - appointments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/appointments/{id}/cancel\n  method: post\n  operationId: cancelAppointmentV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - appointments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/walkin/{token}\n  method: get\n  operationId: getWalkinStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/walkin/{token}\n  method: delete\n  operationId: leaveWalkinLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/manage/{token}\n  method: patch\n  operationId: guestRescheduleBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/manage/{token}\n  method: put\n  operationId: guestSubmitIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/manage/{token}\n  method: post\n  operationId: guestMessageVenue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/manage/{token}\n  method: delete\n  operationId:\
  \ guestCancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations\n  method: get\n  operationId: listReservationsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reservations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reservations\n  method: post\n  operationId: createReservationV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tables\n  method: get\n \
  \ operationId: listTablesV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - tables:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reservations/{id}\n  method: patch\n  operationId: updateReservationV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations/{id}/cancel\n  method: post\n  operationId: cancelReservationV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/v1/reservations/{id}/status\n  method: post\n  operationId: setReservationStatusV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations/{id}/table\n  method: post\n  operationId: moveReservationTableV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations/{id}/checks\n  method: get\n  operationId: listReservationChecksV1\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - reservations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reservations/{id}/checks\n  method: post\n  operationId: recordReservationCheckV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - reservations:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/service-periods\n  method: get\n  operationId: listServicePeriodsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - service-periods:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/appointment-waitlist/{token}\n  method: post\n  operationId: leaveAppointmentWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/availability\n  method: get\n  operationId: getAppointmentAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/appointment-waitlist\n  method: post\n  operationId: joinAppointmentWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/appointments\n  method: post\n  operationId: createGuestAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/promo-codes/validate\n  method: post\n  operationId: validatePromoCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/enquiries\n  method: post\n  operationId: createGroupEnquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/waitlist\n  method: post\n  operationId: joinWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/walkin\n  method: post\n  operationId: joinWalkinLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/reservations/availability\n  method: get\n  operationId: getReservationAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/siblings\n  method: get\n  operationId: getSisterVenueAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/reservations/table-options\n  method: get\n  operationId: getReservationTableOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/book/{slug}/reservations\n  method: post\n  operationId: holdTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/reservations/{id}\n  method: patch\n  operationId: confirmHeldTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/book/{slug}/reservations/{id}\n  method: delete\n  operationId: releaseHeldTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/book/{slug}/reservations/{id}/codes\n  method: post\n  operationId: previewReservationCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhookV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhookV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients\n  method: get\n  operationId: listClientsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - clients:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organization\n  method: get\n  operationId: getOrganizationV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - organization:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/availability\n  method: get\n  operationId: getAvailabilityV1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - availability:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gaplessly-com/agentic-access/gaplessly-com-agentic-access.yml
summary_line: 43 operations · 26 acting
tags:
- Company
- Booking
- Software-as-a-Service
- Restaurant
- Scheduling
---
