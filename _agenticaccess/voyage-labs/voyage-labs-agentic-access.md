---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 25
api_specs:
- filename: voyage-labs-agents-api-openapi.yml
  format: yaml
  label: Voyage Labs Agents API
  slug: voyage-labs-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-agents-api-openapi.yml
- filename: voyage-labs-booking-api-openapi.yml
  format: yaml
  label: Voyage Labs Booking API
  slug: voyage-labs-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-booking-api-openapi.yml
- filename: voyage-labs-health-api-openapi.yml
  format: yaml
  label: Voyage Labs Health API
  slug: voyage-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-health-api-openapi.yml
- filename: voyage-labs-hotels-api-openapi.yml
  format: yaml
  label: Voyage Labs Hotels API
  slug: voyage-labs-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-hotels-api-openapi.yml
- filename: voyage-labs-internal-api-openapi.yml
  format: yaml
  label: Voyage Labs Internal API
  slug: voyage-labs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-internal-api-openapi.yml
- filename: voyage-labs-reference-api-openapi.yml
  format: yaml
  label: Voyage Labs Reference API
  slug: voyage-labs-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-reference-api-openapi.yml
- filename: voyage-labs-search-api-openapi.yml
  format: yaml
  label: Voyage Labs Search API
  slug: voyage-labs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-search-api-openapi.yml
- filename: voyage-labs-traveller-api-openapi.yml
  format: yaml
  label: Voyage Labs Traveller API
  slug: voyage-labs-traveller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-traveller-api-openapi.yml
- filename: voyage-labs-r-api-openapi.yml
  format: yaml
  label: Voyage Labs R API
  slug: voyage-labs-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-r-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Voyage Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/flights/bookings/{booking_id}/payment-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/flights/bookings/{booking_id}/payment/card
operation_count: 32
overview: 'Voyage Labs exposes 32 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 5 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Voyage Labs
provider_slug: voyage-labs
slug: voyage-labs-agentic-access
source_filename: voyage-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/voyage-labs-flights-openapi.yml, openapi/voyage-labs-hotels-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 25\n    acting: 7\n  by_consequence:\n    read: 25\n    write: 5\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/flights/search\n  method: get\n  operationId: searchFlights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flights/search\n  method: post\n  operationId: searchFlightsWithBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/flights/search/{search_id}\n  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/itineraries/{id}\n  method: get\n  operationId: getItinerary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/airlines\n  method: get\n  operationId: listAirlines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flights/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools.json\n  method: get\n  operationId: getTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getAgentGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /logos/{code}.png\n  method: get\n  operationId: getLogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/{token}\n  method:\
  \ get\n  operationId: resolveBookingLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /go\n  method: get\n  operationId: openBookingLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flights/bookings/requirements\n  method: post\n  operationId: getBookingRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flights/bookings\n  method: post\n  operationId: createBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}\n  method: get\n  operationId: getBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/flights/bookings/{booking_id}/payment-link\n  method: post\n  operationId: createBookingPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}/payment/card\n  method: post\n  operationId: payBookingWithCard\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}/price/accept\n  method: post\n  operationId: acceptBookingPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}/rehold\n  method: post\n  operationId: reholdBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}/cancellation/quote\n  method: post\n  operationId: quoteBookingCancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/bookings/{booking_id}/cancellation/confirm\n  method: post\n  operationId: confirmBookingCancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hotels/search\n  method: get\n  operationId: searchHotels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/search\n  method: post\n  operationId: searchHotelsByBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/search/{search_id}\n  method: get\n  operationId: getHotelSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/rates/{hotel_id}\n  method: get\n  operationId: getHotelRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/places\n  method: get\n  operationId: searchHotelPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/usage\n  method:\
  \ get\n  operationId: getHotelUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/{token}\n  method: get\n  operationId: openBookingLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/health\n  method: get\n  operationId: hotelsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/voyage-labs/agentic-access/voyage-labs-agentic-access.yml
summary_line: 32 operations · 7 acting
tags:
- Company
- Travel
- Flights
- Hotels
- Search
- AI Agents
- MCP
- Travel Booking
---
