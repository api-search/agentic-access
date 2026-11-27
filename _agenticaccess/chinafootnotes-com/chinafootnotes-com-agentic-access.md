---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: chinafootnotes-com-booking-api-openapi.yml
  format: yaml
  label: China Footnotes Booking API
  slug: chinafootnotes-com-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-booking-api-openapi.yml
- filename: chinafootnotes-com-changes-api-openapi.yml
  format: yaml
  label: China Footnotes Changes API
  slug: chinafootnotes-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-changes-api-openapi.yml
- filename: chinafootnotes-com-cities-api-openapi.yml
  format: yaml
  label: China Footnotes Cities API
  slug: chinafootnotes-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-cities-api-openapi.yml
- filename: chinafootnotes-com-events-api-openapi.yml
  format: yaml
  label: China Footnotes Events API
  slug: chinafootnotes-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-events-api-openapi.yml
- filename: chinafootnotes-com-places-api-openapi.yml
  format: yaml
  label: China Footnotes Places API
  slug: chinafootnotes-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-places-api-openapi.yml
- filename: chinafootnotes-com-pretrip-api-openapi.yml
  format: yaml
  label: China Footnotes Pretrip API
  slug: chinafootnotes-com-pretrip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-pretrip-api-openapi.yml
- filename: chinafootnotes-com-status-api-openapi.yml
  format: yaml
  label: China Footnotes Status API
  slug: chinafootnotes-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-status-api-openapi.yml
- filename: chinafootnotes-com-updates-api-openapi.yml
  format: yaml
  label: China Footnotes Updates API
  slug: chinafootnotes-com-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinafootnotes-com/openapi/chinafootnotes-com-updates-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: China Footnotes Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'China Footnotes exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: China Footnotes
provider_slug: chinafootnotes-com
slug: chinafootnotes-com-agentic-access
source_filename: chinafootnotes-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/chinafootnotes-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /api/places\n  method: get\n  operationId: searchPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{id}\n  method: get\n  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/updates\n  method: get\n  operationId: getUpdates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: getDataStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pretrip\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pretrip/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities/{id}\n  method: get\n  operationId: getCity\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/changes\n  method: get\n  operationId: getChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/booking\n  method: get\n  operationId: getBookingTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chinafootnotes-com/agentic-access/chinafootnotes-com-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Travel
- China
- Travel Guides
- Tourism
- Open Data
- MCP
- Llms.txt
---
