---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: axel-travel-account-api-openapi.yml
  format: yaml
  label: Axel Travel Account API
  slug: axel-travel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-account-api-openapi.yml
- filename: axel-travel-flights-api-openapi.yml
  format: yaml
  label: Axel Travel Flights API
  slug: axel-travel-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-flights-api-openapi.yml
- filename: axel-travel-hotels-api-openapi.yml
  format: yaml
  label: Axel Travel Hotels API
  slug: axel-travel-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axel-travel/openapi/axel-travel-hotels-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Axel Travel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Axel Travel exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axel Travel
provider_slug: axel-travel
slug: axel-travel-agentic-access
source_filename: axel-travel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/axel-travel-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/fares/saved\n  method: get\n  operationId: saved_fares_agent_fares_saved_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/flight-searches\n  method: post\n  operationId: search_agent_flight_searches_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /agent/flight-searches/{observation_id}/select\n  method: post\n  operationId: select_agent_flight_searches__observation_id__select_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/flight-quotes/{token}\n  method: get\n  operationId: read_offer_agent_flight_quotes__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/flight-quotes/{token}/claim\n  method: post\n  operationId: claim_offer_agent_flight_quotes__token__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/hotel-quotes/{token}/claim\n  method: post\n  operationId: claim_hotel_quote_agent_hotel_quotes__token__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/me\n  method: get\n  operationId: me_agent_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/trips\n  method: get\n  operationId: trips_agent_trips_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/axel-travel/agentic-access/axel-travel-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Travel
- Artificial Intelligence
- Booking
- Flights
- Hotels
---
