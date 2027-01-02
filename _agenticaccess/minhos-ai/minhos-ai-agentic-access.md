---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: minhos-ai-bookings-api-openapi.yml
  format: yaml
  label: minhOS Bookings API
  slug: minhos-ai-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-bookings-api-openapi.yml
- filename: minhos-ai-brands-api-openapi.yml
  format: yaml
  label: minhOS Brands API
  slug: minhos-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-brands-api-openapi.yml
- filename: minhos-ai-quotes-api-openapi.yml
  format: yaml
  label: minhOS Quotes API
  slug: minhos-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-quotes-api-openapi.yml
- filename: minhos-ai-trips-api-openapi.yml
  format: yaml
  label: minhOS Trips API
  slug: minhos-ai-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-trips-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: minhOS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'minhOS exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: minhOS
provider_slug: minhos-ai
slug: minhos-ai-agentic-access
source_filename: minhos-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/minhos-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /brands/{brand}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips\n  method: get\n  operationId: searchTrips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips/{trip_id}\n  method: get\n  operationId: getTrip\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips/{trip_id}/departures\n  method: get\n  operationId: listDepartures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings\n  method: post\n  operationId: createBookingHold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings/{booking_id}\n  method: get\n  operationId: getBookingStatus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/minhos-ai/agentic-access/minhos-ai-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Travel
- Booking
---
