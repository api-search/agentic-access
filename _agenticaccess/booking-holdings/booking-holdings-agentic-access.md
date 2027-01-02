---
acting_count: 39
action_class_counts:
  acting: 39
api_specs:
- filename: booking-holdings-accommodations-api-openapi.yml
  format: yaml
  label: Booking Holdings Accommodations API
  slug: booking-holdings-accommodations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-accommodations-api-openapi.yml
- filename: booking-holdings-attachments-api-openapi.yml
  format: yaml
  label: Booking Holdings Attachments API
  slug: booking-holdings-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-attachments-api-openapi.yml
- filename: booking-holdings-cars-api-openapi.yml
  format: yaml
  label: Booking Holdings Cars API
  slug: booking-holdings-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-cars-api-openapi.yml
- filename: booking-holdings-common-languages-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/languages API
  slug: booking-holdings-common-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-languages-api-openapi.yml
- filename: booking-holdings-common-locations-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/locations API
  slug: booking-holdings-common-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-locations-api-openapi.yml
- filename: booking-holdings-common-payments-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/payments API
  slug: booking-holdings-common-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-payments-api-openapi.yml
- filename: booking-holdings-conversations-api-openapi.yml
  format: yaml
  label: Booking Holdings Conversations API
  slug: booking-holdings-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-conversations-api-openapi.yml
- filename: booking-holdings-messages-api-openapi.yml
  format: yaml
  label: Booking Holdings Messages API
  slug: booking-holdings-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-messages-api-openapi.yml
- filename: booking-holdings-orders-api-openapi.yml
  format: yaml
  label: Booking Holdings Orders API
  slug: booking-holdings-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-orders-api-openapi.yml
- filename: booking-holdings-connection-status-api-openapi.yml
  format: yaml
  label: Booking Holdings Connection status API
  slug: booking-holdings-connection-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-connection-status-api-openapi.yml
- filename: booking-holdings-connections-api-openapi.yml
  format: yaml
  label: Booking Holdings Connections API
  slug: booking-holdings-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-connections-api-openapi.yml
- filename: booking-holdings-disconnection-summaries-api-openapi.yml
  format: yaml
  label: Booking Holdings Disconnection summaries API
  slug: booking-holdings-disconnection-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-disconnection-summaries-api-openapi.yml
- filename: booking-holdings-requests-api-openapi.yml
  format: yaml
  label: Booking Holdings Requests API
  slug: booking-holdings-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-requests-api-openapi.yml
consequence_counts:
  physical: 11
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Booking Holdings Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /common/payments/cards
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /common/payments/currencies
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/details/accommodations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/details/cars
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/details/flights
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/modify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/preview
operation_count: 39
overview: 'Booking Holdings exposes 39 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 write and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Booking Holdings
provider_slug: booking-holdings
slug: booking-holdings-agentic-access
source_filename: booking-holdings-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/booking-com-demand-api.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 39\n  by_consequence:\n    write: 28\n    physical: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /accommodations/search\n  method: post\n  operationId: accommodationsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/availability\n  method: post\n  operationId: accommodationsAvailability\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/bulk-availability\n  method: post\n  operationId: accommodationsBulkAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/chains\n  method: post\n  operationId: accommodationsChains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /accommodations/constants\n  method: post\n  operationId: accommodationsConstants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/details\n  method: post\n  operationId: accommodationsDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/details/changes\n  method: post\n  operationId: accommodationsDetailsChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/reviews\n  method: post\n  operationId: accommodationsReviews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accommodations/reviews/scores\n  method: post\n  operationId: accommodationsReviewsScores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/languages\n  method: post\n  operationId: commonLanguages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/locations/airports\n  method: post\n  operationId: commonLocationsAirports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/locations/cities\n  method: post\n  operationId: commonLocationsCities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/locations/countries\n  method: post\n  operationId:\
  \ commonLocationsCountries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/locations/districts\n  method: post\n  operationId: commonLocationsDistricts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/locations/landmarks\n  method: post\n  operationId: commonLocationsLandmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /common/locations/regions\n  method: post\n  operationId: commonLocationsRegions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/payments/cards\n  method: post\n  operationId: commonPaymentsCards\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /common/payments/currencies\n  method: post\n  operationId: commonPaymentsCurrencies\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/preview\n  method: post\n  operationId: ordersPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/create\n  method: post\n  operationId: ordersCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /orders/details\n  method: post\n  operationId: ordersDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/details/accommodations\n  method: post\n  operationId: ordersDetailsAccommodations\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/details/cars\n  method: post\n  operationId: ordersDetailsCars\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/details/flights\n  method: post\n  operationId: ordersDetailsFlights\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/modify\n  method: post\n  operationId: ordersModify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/cancel\n  method: post\n  operationId: ordersCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/search\n  method: post\n  operationId: carsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/depots\n  method: post\n  operationId: carsDepots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/depots/reviews/scores\n  method: post\n  operationId: carsDepotsReviewsScores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/details\n  method: post\n  operationId: carsDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/suppliers\n  method: post\n  operationId: carsSuppliers\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/constants\n  method: post\n  operationId: carsConstants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/send\n  method: post\n  operationId: messagesSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /messages/conversations\n  method: post\n  operationId: messagesConversations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/latest\n  method: post\n  operationId: messagesLatest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/latest/confirm\n  method: post\n  operationId: messagesLatestConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/attachments/upload\n  method: post\n  operationId: messagesAttachmentsUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/attachments/download\n  method: post\n  operationId: messagesAttachmentsDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/attachments/metadata\n  method: post\n  operationId: messagesAttachmentsMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/booking-holdings/agentic-access/booking-holdings-agentic-access.yml
summary_line: 39 operations · 39 acting
tags:
- Accommodation
- Airlines
- Car Rentals
- Hospitality
- Hotels
- Restaurant
- Travel
---
