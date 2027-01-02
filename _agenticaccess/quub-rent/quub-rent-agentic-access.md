---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: quub-rent-bookings-api-openapi.yml
  format: yaml
  label: Quub Bookings API
  slug: quub-rent-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-bookings-api-openapi.yml
- filename: quub-rent-guides-api-openapi.yml
  format: yaml
  label: Quub Guides API
  slug: quub-rent-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-guides-api-openapi.yml
- filename: quub-rent-hotels-api-openapi.yml
  format: yaml
  label: Quub Hotels API
  slug: quub-rent-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-hotels-api-openapi.yml
- filename: quub-rent-keys-api-openapi.yml
  format: yaml
  label: Quub Keys API
  slug: quub-rent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-keys-api-openapi.yml
- filename: quub-rent-status-api-openapi.yml
  format: yaml
  label: Quub Status API
  slug: quub-rent-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quub-rent/openapi/quub-rent-status-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Quub exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quub
provider_slug: quub-rent
slug: quub-rent-agentic-access
source_filename: quub-rent-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quub-rent-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchHotels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hotels/{id}\n  method: get\n  operationId: getHotel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations\n  method: get\n  operationId: listDestinations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/{slug}\n  method: get\n  operationId: getDestinationGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tourist-tax\n  method: get\n  operationId: getTouristTax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prebook\n  method: post\n  operationId: prebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings\n  method: get\n  operationId: listBookings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings/{id}\n  method: get\n  operationId: getBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings/{id}/cancel\n  method: post\n  operationId: cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: post\n  operationId: requestApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/quub-rent/agentic-access/quub-rent-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Hospitality
- Travel
- Booking
- Hotels
- Apartments
---
