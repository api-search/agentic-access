---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 12
api_specs:
- filename: extralingo-com-bookings-api-openapi.yml
  format: yaml
  label: Extralingo Bookings API
  slug: extralingo-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-bookings-api-openapi.yml
- filename: extralingo-com-destinations-api-openapi.yml
  format: yaml
  label: Extralingo Destinations API
  slug: extralingo-com-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-destinations-api-openapi.yml
- filename: extralingo-com-meta-api-openapi.yml
  format: yaml
  label: Extralingo Meta API
  slug: extralingo-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-meta-api-openapi.yml
- filename: extralingo-com-schools-api-openapi.yml
  format: yaml
  label: Extralingo Schools API
  slug: extralingo-com-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-schools-api-openapi.yml
- filename: extralingo-com-trips-api-openapi.yml
  format: yaml
  label: Extralingo Trips API
  slug: extralingo-com-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extralingo-com/openapi/extralingo-com-trips-api-openapi.yml
consequence_counts:
  read: 12
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Extralingo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Extralingo exposes 16 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Extralingo
provider_slug: extralingo-com
slug: extralingo-com-agentic-access
source_filename: extralingo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/extralingo-com-bookings-api-openapi.yml, openapi/extralingo-com-destinations-api-openapi.yml,\n  openapi/extralingo-com-meta-api-openapi.yml, openapi/extralingo-com-schools-api-openapi.yml,\n  openapi/extralingo-com-trips-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 4\n    connected: 12\n  by_consequence:\n    write: 4\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /bookings\n  method: post\n  operationId: createBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes\n  method: post\n  operationId: requestQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /header-search/destinations\n  method: get\n  operationId: searchDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /header-search/bootstrap\n  method: get\n  operationId: getSearchBootstrap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school-finder/search\n  method: get\n  operationId: searchSchoolsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school-finder/search\n  method: post\n  operationId: searchSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school-finder/filters\n  method: get\n  operationId: getSchoolFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{schoolId}\n  method: get\n  operationId: getSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{schoolId}/courses\n\
  \  method: get\n  operationId: listCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{schoolId}/starting-dates\n  method: get\n  operationId: listStartingDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{schoolId}/accommodations\n  method: get\n  operationId: listAccommodations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips\n  method: post\n  operationId: saveTrip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /trips/{tripId}\n  method: get\n  operationId: getTrip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips/{tripId}/email\n  method: post\n  operationId: emailTrip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trips/{tripId}/price\n  method: post\n  operationId: calculateTripPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/extralingo-com/agentic-access/extralingo-com-agentic-access.yml
summary_line: 16 operations · 4 acting
tags:
- Education
- Language Learning
- Travel
- Comparison
- Reviews
---
