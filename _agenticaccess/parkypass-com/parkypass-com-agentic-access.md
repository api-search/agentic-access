---
acting_count: 0
action_class_counts:
  connected: 30
api_specs:
- filename: parkypass-com-live-api-openapi.yml
  format: yaml
  label: Parky Live API
  slug: parkypass-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-live-api-openapi.yml
- filename: parkypass-com-meta-api-openapi.yml
  format: yaml
  label: Parky Meta API
  slug: parkypass-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-meta-api-openapi.yml
- filename: parkypass-com-parks-api-openapi.yml
  format: yaml
  label: Parky Parks API
  slug: parkypass-com-parks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-parks-api-openapi.yml
- filename: parkypass-com-resorts-api-openapi.yml
  format: yaml
  label: Parky Resorts API
  slug: parkypass-com-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-resorts-api-openapi.yml
- filename: parkypass-com-rides-api-openapi.yml
  format: yaml
  label: Parky Rides API
  slug: parkypass-com-rides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkypass-com/openapi/parkypass-com-rides-api-openapi.yml
consequence_counts:
  read: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Parky Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Parky exposes 30 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parky
provider_slug: parkypass-com
slug: parkypass-com-agentic-access
source_filename: parkypass-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/parkypass-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 30\n  by_consequence:\n    read: 30\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/waits/stream\n  method: get\n  operationId: streamParkWaits\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: parky_find_experience\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/waits\n  method: get\n  operationId: parky_get_waits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/hours\n  method: get\n  operationId: parky_get_hours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/crowds\n  method: get\n  operationId: parky_get_crowd_outlook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/lightning-lane\n  method: get\n  operationId: parky_get_lightning_lane\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rides/{ride_id}/best-times\n  method: get\n  operationId: parky_get_best_time\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/reliability\n  method: get\n  operationId: parky_get_ride_reliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rides/{ride_id}\n  method: get\n  operationId: parky_get_ride_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/parks/{park_id}/showtimes\n  method: get\n  operationId: parky_get_showtimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/outages\n  method: get\n  operationId: parky_get_ride_outages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rides/{ride_id}/outages\n  method: get\n  operationId: getRideOutages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/outages/today\n  method: get\n  operationId: getParkOutagesToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/conditions\n  method:\
  \ get\n  operationId: parky_get_park_conditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/tickets\n  method: get\n  operationId: parky_get_ticket_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/park-availability\n  method: get\n  operationId: parky_get_park_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buses\n  method: get\n  operationId: parky_get_bus_times\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/buses/stops\n  method: get\n  operationId: listBusStops\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/buses\n  method: get\n  operationId: getBusDepartures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/events\n  method: get\n  operationId: parky_get_event_nights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks\n  method: get\n  operationId: parky_list_parks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/rides\n  method: get\n  operationId: parky_list_park_rides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/rides/{ride_id}\n  method: get\n  operationId: parky_get_park_ride\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parks/{park_id}/crowds/actuals\n  method: get\n  operationId: parky_get_crowd_actuals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rides/{ride_id}/history\n  method: get\n  operationId: parky_get_ride_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts\n  method: get\n  operationId: parky_list_resorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}\n\
  \  method: get\n  operationId: parky_get_resort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resorts/{resort}/hotel-availability\n  method: get\n  operationId: parky_get_hotel_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/parkypass-com/agentic-access/parkypass-com-agentic-access.yml
summary_line: 30 operations
tags:
- Company
- Theme Park
- Mobile App
- Travel
- Disney
- Universal
---
