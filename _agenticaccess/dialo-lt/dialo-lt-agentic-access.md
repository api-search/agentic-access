---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: dialo-lt-feed-api-openapi.yml
  format: yaml
  label: Dialo.lt Feed API
  slug: dialo-lt-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-feed-api-openapi.yml
- filename: dialo-lt-numbers-api-openapi.yml
  format: yaml
  label: Dialo.lt Numbers API
  slug: dialo-lt-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-numbers-api-openapi.yml
- filename: dialo-lt-places-api-openapi.yml
  format: yaml
  label: Dialo.lt Places API
  slug: dialo-lt-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-lt/openapi/dialo-lt-places-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dialo.lt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Dialo.lt exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dialo.lt
provider_slug: dialo-lt
slug: dialo-lt-agentic-access
source_filename: dialo-lt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/dialo-lt-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /numbers/{number}\n  method: get\n  operationId: lookupNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /numbers/{number}/reviews\n  method: get\n  operationId: getReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /areas\n  method: get\n  operationId: listAreas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /areas/{slug}\n  method: get\n  operationId: getArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carriers\n  method: get\n  operationId: listCarriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carriers/{slug}\n  method: get\n  operationId: getCarrier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dialo-lt/agentic-access/dialo-lt-agentic-access.yml
summary_line: 7 operations
tags:
- Caller ID
- Phone Numbers
- Reverse Phone Lookup
- Spam Calls
- Lithuania
- Telecommunications
- MCP
- A2A
- Open Data
---
