---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: siscoirrigation-com-book-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Book API
  slug: siscoirrigation-com-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-book-api-openapi.yml
- filename: siscoirrigation-com-cancel-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Cancel API
  slug: siscoirrigation-com-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-cancel-api-openapi.yml
- filename: siscoirrigation-com-coverage-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Coverage API
  slug: siscoirrigation-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-coverage-api-openapi.yml
- filename: siscoirrigation-com-hold-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Hold API
  slug: siscoirrigation-com-hold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-hold-api-openapi.yml
- filename: siscoirrigation-com-release-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Release API
  slug: siscoirrigation-com-release-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-release-api-openapi.yml
- filename: siscoirrigation-com-status-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Status API
  slug: siscoirrigation-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-status-api-openapi.yml
- filename: siscoirrigation-com-times-api-openapi.yml
  format: yaml
  label: Texas Allied Landscape & SISCO Irrigation Times API
  slug: siscoirrigation-com-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siscoirrigation-com/openapi/siscoirrigation-com-times-api-openapi.yml
consequence_counts:
  read: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Texas Allied Landscape & SISCO Irrigation Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Texas Allied Landscape & SISCO Irrigation exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Texas Allied Landscape & SISCO Irrigation
provider_slug: siscoirrigation-com
slug: siscoirrigation-com-agentic-access
source_filename: siscoirrigation-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/siscoirrigation-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 5\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /coverage\n  method: post\n  operationId: check_service\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /times\n  method: post\n  operationId: list_arrival_windows\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hold\n  method: post\n  operationId: hold_arrival_window\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /release\n  method: post\n  operationId: release_hold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /book\n  method: post\n  operationId: bookSlot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancel\n  method: post\n  operationId: cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: post\n  operationId: get_booking_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/siscoirrigation-com/agentic-access/siscoirrigation-com-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Company
- Irrigation
- Landscaping
- Home Services
- Booking
- Scheduling
- San Antonio
---
