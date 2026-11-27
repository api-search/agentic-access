---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 11
api_specs:
- filename: heyyumi-ai-categories-api-openapi.yml
  format: yaml
  label: Heyyumi AI Categories API
  slug: heyyumi-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-categories-api-openapi.yml
- filename: heyyumi-ai-live-status-api-openapi.yml
  format: yaml
  label: Heyyumi AI Live Status API
  slug: heyyumi-ai-live-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-live-status-api-openapi.yml
- filename: heyyumi-ai-meta-api-openapi.yml
  format: yaml
  label: Heyyumi AI Meta API
  slug: heyyumi-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-meta-api-openapi.yml
- filename: heyyumi-ai-places-api-openapi.yml
  format: yaml
  label: Heyyumi AI Places API
  slug: heyyumi-ai-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-places-api-openapi.yml
- filename: heyyumi-ai-regions-api-openapi.yml
  format: yaml
  label: Heyyumi AI Regions API
  slug: heyyumi-ai-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-regions-api-openapi.yml
- filename: heyyumi-ai-reservations-api-openapi.yml
  format: yaml
  label: Heyyumi AI Reservations API
  slug: heyyumi-ai-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-reservations-api-openapi.yml
- filename: heyyumi-ai-stats-api-openapi.yml
  format: yaml
  label: Heyyumi AI Stats API
  slug: heyyumi-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heyyumi-ai/openapi/heyyumi-ai-stats-api-openapi.yml
consequence_counts:
  read: 11
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Heyyumi AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Heyyumi AI exposes 13 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Heyyumi AI
provider_slug: heyyumi-ai
slug: heyyumi-ai-agentic-access
source_filename: heyyumi-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/heyyumi-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 11\n    acting: 2\n  by_consequence:\n    read: 11\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/places\n  method: get\n  operationId: list-places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places/nearby\n  method: get\n  operationId: nearby-places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places/{id}\n  method:\
  \ get\n  operationId: get-place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places/{id}/history\n  method: get\n  operationId: place-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regions\n  method: get\n  operationId: list-regions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: list-categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/meta\n  method: get\n  operationId: meta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reservations\n  method: post\n  operationId: create-reservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations/{id}\n  method: get\n  operationId: get-reservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live-status\n  method: post\n  operationId: create-live-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/live-status\n  method: get\n  operationId: search-live-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live-status/{queryId}\n  method: get\n  operationId: get-live-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/heyyumi-ai/agentic-access/heyyumi-ai-agentic-access.yml
summary_line: 13 operations · 2 acting
tags:
- Company
---
