---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: serpwiz-com-account-api-openapi.yml
  format: yaml
  label: SerpWiz Account API
  slug: serpwiz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-account-api-openapi.yml
- filename: serpwiz-com-batches-api-openapi.yml
  format: yaml
  label: SerpWiz Batches API
  slug: serpwiz-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-batches-api-openapi.yml
- filename: serpwiz-com-google-api-openapi.yml
  format: yaml
  label: SerpWiz Google API
  slug: serpwiz-com-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-api-openapi.yml
- filename: serpwiz-com-rank-tracker-api-openapi.yml
  format: yaml
  label: SerpWiz Rank Tracker API
  slug: serpwiz-com-rank-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-tracker-api-openapi.yml
- filename: serpwiz-com-google-maps-api-openapi.yml
  format: yaml
  label: SerpWiz Google Maps API
  slug: serpwiz-com-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-maps-api-openapi.yml
- filename: serpwiz-com-google-search-api-openapi.yml
  format: yaml
  label: SerpWiz Google Search API
  slug: serpwiz-com-google-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-google-search-api-openapi.yml
- filename: serpwiz-com-payments-api-openapi.yml
  format: yaml
  label: SerpWiz Payments API
  slug: serpwiz-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-payments-api-openapi.yml
- filename: serpwiz-com-rank-api-openapi.yml
  format: yaml
  label: SerpWiz Rank API
  slug: serpwiz-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpwiz-com/openapi/serpwiz-com-rank-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SerpWiz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'SerpWiz exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SerpWiz
provider_slug: serpwiz-com
slug: serpwiz-com-agentic-access
source_filename: serpwiz-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/serpwiz-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /google/search\n  method: get\n  operationId: googleSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /google/maps\n  method: get\n  operationId: googleMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches\n  method: post\n  operationId:\
  \ createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches\n  method: get\n  operationId: listBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{id}/cancel\n  method: post\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /google/rank\n  method: get\n  operationId: googleRank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /google/maps/rank\n  method: get\n  operationId: googleMapsRank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rank-tracker/projects\n  method: get\n  operationId: rankProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rank-tracker/projects/{id}\n  method: get\n  operationId: rankProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/serpwiz-com/agentic-access/serpwiz-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Search
- Google
- Real-Time
- SERP
- Search API
- Maps API
- Real‑time Data
- Developer Tools
- AI Agents
- Pricing
---
