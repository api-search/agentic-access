---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 12
api_specs:
- filename: filmstills-io-clips-api-openapi.yml
  format: yaml
  label: filmstills Clips API
  slug: filmstills-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-clips-api-openapi.yml
- filename: filmstills-io-films-api-openapi.yml
  format: yaml
  label: filmstills Films API
  slug: filmstills-io-films-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-films-api-openapi.yml
- filename: filmstills-io-saved-api-openapi.yml
  format: yaml
  label: filmstills Saved API
  slug: filmstills-io-saved-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-saved-api-openapi.yml
- filename: filmstills-io-search-api-openapi.yml
  format: yaml
  label: filmstills Search API
  slug: filmstills-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-search-api-openapi.yml
- filename: filmstills-io-shots-api-openapi.yml
  format: yaml
  label: filmstills Shots API
  slug: filmstills-io-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filmstills-io/openapi/filmstills-io-shots-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: filmstills Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /frames/{id}/clips
operation_count: 20
overview: 'filmstills exposes 20 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: filmstills
provider_slug: filmstills-io
slug: filmstills-io-agentic-access
source_filename: filmstills-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/filmstills-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 12\n    acting: 8\n  by_consequence:\n    read: 12\n    physical: 1\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/image\n  method: post\n  operationId: searchByImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lines\n  method: get\n \
  \ operationId: lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames/{id}/similar\n  method: get\n  operationId: similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames/{id}\n  method: get\n  operationId: frame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames/{id}/image\n  method: get\n  operationId: image\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /frames/{id}/clips\n  method: post\n  operationId: orderClip\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clips/{id}\n  method: get\n  operationId: clip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /films\n  method: get\n  operationId: films\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /films/{slug}\n  method: get\n  operationId: film\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /films/{slug}/frames\n  method: get\n  operationId: filmFrames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /saved\n  method: get\n  operationId: saved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved/{id}\n  method: put\n  operationId: save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved/{id}\n  method: delete\n  operationId: unsave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders\n  method: get\n  operationId: folders\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folder}\n  method: patch\n  operationId: renameFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folder}\n  method: delete\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folder}/frames/{id}\n  method: put\n  operationId: addToFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{folder}/frames/{id}\n  method: delete\n  operationId: removeFromFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/filmstills-io/agentic-access/filmstills-io-agentic-access.yml
summary_line: 20 operations · 8 acting
tags:
- Film
- Image
- Search
- Media
- Video
- MCP
- Creative Tools
- Reference Images
---
