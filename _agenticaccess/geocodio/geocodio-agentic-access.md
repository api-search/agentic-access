---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: geocodio-lists-api-openapi.yml
  format: yaml
  label: Geocodio Lists API
  slug: geocodio-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-lists-api-openapi.yml
- filename: geocodio-distance-api-openapi.yml
  format: yaml
  label: Geocodio Distance API
  slug: geocodio-distance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-api-openapi.yml
- filename: geocodio-distance-jobs-api-openapi.yml
  format: yaml
  label: Geocodio Distance Jobs API
  slug: geocodio-distance-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-jobs-api-openapi.yml
- filename: geocodio-distance-matrix-api-openapi.yml
  format: yaml
  label: Geocodio Distance Matrix API
  slug: geocodio-distance-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-distance-matrix-api-openapi.yml
- filename: geocodio-geocode-api-openapi.yml
  format: yaml
  label: Geocodio Geocode API
  slug: geocodio-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-geocode-api-openapi.yml
- filename: geocodio-reverse-api-openapi.yml
  format: yaml
  label: Geocodio Reverse API
  slug: geocodio-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocodio/openapi/geocodio-reverse-api-openapi.yml
consequence_counts:
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Geocodio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Geocodio exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Geocodio
provider_slug: geocodio
slug: geocodio-agentic-access
source_filename: geocodio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/geocodio-distance-api-openapi.yml, openapi/geocodio-distance-jobs-api-openapi.yml,\n  openapi/geocodio-distance-matrix-api-openapi.yml, openapi/geocodio-geocode-api-openapi.yml,\n  openapi/geocodio-lists-api-openapi.yml, openapi/geocodio-reverse-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /distance\n  method: get\n  operationId: distanceSingle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distance-jobs\n\
  \  method: get\n  operationId: distanceMatrixList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distance-jobs\n  method: post\n  operationId: distanceMatrixCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /distance-jobs/{identifier}\n  method: get\n  operationId: distanceMatrixStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distance-jobs/{identifier}\n  method: delete\n  operationId: distanceMatrixDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /distance-jobs/{identifier}/download\n  method: get\n  operationId: distanceMatrixDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distance-matrix\n  method: post\n  operationId: distanceMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /geocode\n  method: get\n  operationId: geocodeSingle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /geocode\n  method: post\n  operationId:\
  \ geocodeBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse\n  method: get\n  operationId: parseAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: get\n  operationId: listsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: post\n  operationId: listsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /lists/{id}\n  method: get\n  operationId: listsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{id}\n  method: delete\n  operationId: listsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{id}/download\n  method: get\n  operationId: listsDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reverse\n  method: get\n  operationId: reverseSingle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /reverse\n  method: post\n  operationId: reverseBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/geocodio/agentic-access/geocodio-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Geocoding
- Reverse Geocoding
- Addresses
- Data Append
- Census
- Geospatial
---
