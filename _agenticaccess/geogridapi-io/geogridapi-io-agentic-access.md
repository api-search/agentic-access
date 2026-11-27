---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: geogridapi-io-account-api-openapi.yml
  format: yaml
  label: GeoGridAPI Account API
  slug: geogridapi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geogridapi-io/openapi/geogridapi-io-account-api-openapi.yml
- filename: geogridapi-io-batches-api-openapi.yml
  format: yaml
  label: GeoGridAPI Batches API
  slug: geogridapi-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geogridapi-io/openapi/geogridapi-io-batches-api-openapi.yml
- filename: geogridapi-io-grids-api-openapi.yml
  format: yaml
  label: GeoGridAPI Grids API
  slug: geogridapi-io-grids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geogridapi-io/openapi/geogridapi-io-grids-api-openapi.yml
- filename: geogridapi-io-listings-api-openapi.yml
  format: yaml
  label: GeoGridAPI Listings API
  slug: geogridapi-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geogridapi-io/openapi/geogridapi-io-listings-api-openapi.yml
- filename: geogridapi-io-schedules-api-openapi.yml
  format: yaml
  label: GeoGridAPI Schedules API
  slug: geogridapi-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geogridapi-io/openapi/geogridapi-io-schedules-api-openapi.yml
consequence_counts:
  read: 9
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: GeoGridAPI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/schedules/{id}
operation_count: 14
overview: 'GeoGridAPI exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 4 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GeoGridAPI
provider_slug: geogridapi-io
slug: geogridapi-io-agentic-access
source_filename: geogridapi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/geogridapi-io-account-api-openapi.yml, openapi/geogridapi-io-batches-api-openapi.yml,\n  openapi/geogridapi-io-grids-api-openapi.yml, openapi/geogridapi-io-listings-api-openapi.yml,\n  openapi/geogridapi-io-schedules-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 9\n    acting: 5\n  by_consequence:\n    read: 9\n    write: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method:\
  \ post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grids\n  method: post\n  operationId: createGrid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grids\n  method: get\n  operationId: listGrids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grids/estimate\n  method: post\n  operationId: estimateGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grids/{id}\n  method: get\n  operationId: getGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grids/{id}/image\n  method: get\n  operationId: getGridImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/search\n  method: get\n  operationId: searchPlaces\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: get\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{id}\n  method: patch\n  operationId: updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{id}\n  method: delete\n  operationId: deleteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/geogridapi-io/agentic-access/geogridapi-io-agentic-access.yml
summary_line: 14 operations · 5 acting · 1 human-in-the-loop
tags:
- GeoGridAPI
- Mapping
- SEO
- Business
---
