---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: fantasize-net-check-price-api-openapi.yml
  format: yaml
  label: Fantasize Check Price API
  slug: fantasize-net-check-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-check-price-api-openapi.yml
- filename: fantasize-net-compare-cruise-lines-api-openapi.yml
  format: yaml
  label: Fantasize Compare Cruise Lines API
  slug: fantasize-net-compare-cruise-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-compare-cruise-lines-api-openapi.yml
- filename: fantasize-net-cruise-options-api-openapi.yml
  format: yaml
  label: Fantasize Cruise Options API
  slug: fantasize-net-cruise-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-cruise-options-api-openapi.yml
- filename: fantasize-net-fare-index-api-openapi.yml
  format: yaml
  label: Fantasize Fare Index API
  slug: fantasize-net-fare-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-fare-index-api-openapi.yml
- filename: fantasize-net-get-cruise-api-openapi.yml
  format: yaml
  label: Fantasize Get Cruise API
  slug: fantasize-net-get-cruise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-get-cruise-api-openapi.yml
- filename: fantasize-net-last-minute-cruise-deals-api-openapi.yml
  format: yaml
  label: Fantasize Last Minute Cruise Deals API
  slug: fantasize-net-last-minute-cruise-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-last-minute-cruise-deals-api-openapi.yml
- filename: fantasize-net-port-guide-api-openapi.yml
  format: yaml
  label: Fantasize Port Guide API
  slug: fantasize-net-port-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-port-guide-api-openapi.yml
- filename: fantasize-net-report-problem-api-openapi.yml
  format: yaml
  label: Fantasize Report Problem API
  slug: fantasize-net-report-problem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-report-problem-api-openapi.yml
- filename: fantasize-net-request-trip-help-api-openapi.yml
  format: yaml
  label: Fantasize Request Trip Help API
  slug: fantasize-net-request-trip-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-request-trip-help-api-openapi.yml
- filename: fantasize-net-search-cruises-api-openapi.yml
  format: yaml
  label: Fantasize Search Cruises API
  slug: fantasize-net-search-cruises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantasize-net/openapi/fantasize-net-search-cruises-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fantasize Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Fantasize exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fantasize
provider_slug: fantasize-net
slug: fantasize-net-agentic-access
source_filename: fantasize-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fantasize-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search_cruises\n  method: get\n  operationId: search_cruises\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get_cruise\n  method: get\n  operationId: get_cruise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare_cruise_lines\n  method: get\n\
  \  operationId: compare_cruise_lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/last_minute_cruise_deals\n  method: get\n  operationId: last_minute_cruise_deals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fare_index\n  method: get\n  operationId: fare_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cruise_options\n  method: get\n  operationId: cruise_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/report_problem\n  method: get\n  operationId: report_problem\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/request_trip_help\n  method: get\n  operationId: request_trip_help\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/check_price\n  method: get\n  operationId: check_price\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/port_guide\n  method: get\n  operationId: port_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fantasize-net/agentic-access/fantasize-net-agentic-access.yml
summary_line: 10 operations
tags:
- Cruises
- Last-Minute Deals
- Travel Intelligence
---
