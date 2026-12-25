---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: golfdata-io-account-api-openapi.yml
  format: yaml
  label: golfdata.io Account API
  slug: golfdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-account-api-openapi.yml
- filename: golfdata-io-clubs-api-openapi.yml
  format: yaml
  label: golfdata.io Clubs API
  slug: golfdata-io-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-clubs-api-openapi.yml
- filename: golfdata-io-courses-api-openapi.yml
  format: yaml
  label: golfdata.io Courses API
  slug: golfdata-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-courses-api-openapi.yml
- filename: golfdata-io-download-api-openapi.yml
  format: yaml
  label: golfdata.io Download API
  slug: golfdata-io-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-download-api-openapi.yml
- filename: golfdata-io-feedback-api-openapi.yml
  format: yaml
  label: golfdata.io Feedback API
  slug: golfdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-feedback-api-openapi.yml
- filename: golfdata-io-meta-api-openapi.yml
  format: yaml
  label: golfdata.io Meta API
  slug: golfdata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-meta-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: golfdata.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'golfdata.io exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: golfdata.io
provider_slug: golfdata-io
slug: golfdata-io-agentic-access
source_filename: golfdata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/golfdata-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courses\n  method: get\n  operationId:\
  \ listCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courses/batch\n  method: get\n  operationId: getCourseBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courses/{id}\n  method: get\n  operationId: getCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courses/{id}/greens\n  method: get\n  operationId: getCourseGreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clubs\n  method: get\n  operationId: listClubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/clubs/{id}\n  method: get\n  operationId: getClub\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/releases\n  method: get\n  operationId: listReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/{country}\n  method: get\n  operationId: downloadCountry\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/{country}/greens\n  method: get\n  operationId: downloadCountryGreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports\n  method: post\n  operationId: reportError\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/golfdata-io/agentic-access/golfdata-io-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Company
- Golf
- Golf Courses
- Sports
- Scorecards
- Course Rating
- GPS
- Geolocation
- CSV
- MCP
---
