---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 10
api_specs:
- filename: upsellguru-availability-api-openapi.yml
  format: yaml
  label: UpsellGuru Availability API
  slug: upsellguru-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-availability-api-openapi.yml
- filename: upsellguru-bookedextras-api-openapi.yml
  format: yaml
  label: UpsellGuru Booked Extras API
  slug: upsellguru-bookedextras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-bookedextras-api-openapi.yml
- filename: upsellguru-extratypes-api-openapi.yml
  format: yaml
  label: UpsellGuru Extra Types API
  slug: upsellguru-extratypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-extratypes-api-openapi.yml
- filename: upsellguru-hotels-api-openapi.yml
  format: yaml
  label: UpsellGuru Hotels API
  slug: upsellguru-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-hotels-api-openapi.yml
- filename: upsellguru-reservations-api-openapi.yml
  format: yaml
  label: UpsellGuru Reservations API
  slug: upsellguru-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-reservations-api-openapi.yml
- filename: upsellguru-roomtypes-api-openapi.yml
  format: yaml
  label: UpsellGuru Room Types API
  slug: upsellguru-roomtypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-roomtypes-api-openapi.yml
- filename: upsellguru-roomupgrades-api-openapi.yml
  format: yaml
  label: UpsellGuru Room Upgrades API
  slug: upsellguru-roomupgrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-roomupgrades-api-openapi.yml
- filename: upsellguru-upgradebids-api-openapi.yml
  format: yaml
  label: UpsellGuru Upgrade Bids API
  slug: upsellguru-upgradebids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-upgradebids-api-openapi.yml
- filename: upsellguru-users-api-openapi.yml
  format: yaml
  label: UpsellGuru Users API
  slug: upsellguru-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-users-api-openapi.yml
consequence_counts:
  read: 10
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UpsellGuru Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'UpsellGuru exposes 24 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UpsellGuru
provider_slug: upsellguru
slug: upsellguru-agentic-access
source_filename: upsellguru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/upsellguru-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 10\n    acting: 14\n  by_consequence:\n    read: 10\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /hotels\n  method: get\n  operationId: getHotels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upgrade_bids\n  method: get\n  operationId: getUpgradeBidsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upgrade_bids\n  method: post\n  operationId:\
  \ saveUpgradeBid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upgrade_bids/change_status/{upgradeBidId}\n  method: post\n  operationId: changeUpgradeBidStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room_upgrades\n  method: get\n  operationId: getRoomUpgradesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booked_extras\n  method: get\n  operationId: getBookedExtrasList\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booked_extras\n  method: post\n  operationId: saveBookedExtra\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room_types\n  method: get\n  operationId: getRoomTypesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /room_types\n  method: post\n  operationId: createRoomType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /room_types/{roomTypeId}\n  method: post\n  operationId: updateRoomTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extra_types\n  method: get\n  operationId: getExtraTypesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extra_types\n  method: post\n  operationId: createExtraType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extra_types/{extraTypeId}\n  method: post\n  operationId:\
  \ updateExtraTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations\n  method: post\n  operationId: saveReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations\n  method: get\n  operationId: getReservationsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/{reservationUuid}\n  method: get\n  operationId: getReservation\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations/create_upsell/{reservationUuid}\n  method: post\n  operationId: createReservationUpsell\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/add_event/{reservationUuid}\n  method: post\n  operationId: addReservationEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations/purchasable_extra_types/{reservationUuid}\n  method: get\n  operationId: getReservationPurchasableExtraTypes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}\n  method: post\n  operationId: updateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /users/generate_access_token/{userId}\n  method: post\n  operationId: generateUserAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availability\n  method: post\n  operationId: pushAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/upsellguru/agentic-access/upsellguru-agentic-access.yml
summary_line: 24 operations · 14 acting
tags:
- Company
- Hospitality
- Software-as-a-Service
- Revenue
- Upselling
---
