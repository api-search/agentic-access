---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 3
api_specs:
- filename: tierlistmaps-com-items-api-openapi.yml
  format: yaml
  label: tierlistmaps Items API
  slug: tierlistmaps-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-items-api-openapi.yml
- filename: tierlistmaps-com-maps-api-openapi.yml
  format: yaml
  label: tierlistmaps Maps API
  slug: tierlistmaps-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-maps-api-openapi.yml
- filename: tierlistmaps-com-presets-api-openapi.yml
  format: yaml
  label: tierlistmaps Presets API
  slug: tierlistmaps-com-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tierlistmaps-com/openapi/tierlistmaps-com-presets-api-openapi.yml
consequence_counts:
  read: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: tierlistmaps Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'tierlistmaps exposes 12 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: tierlistmaps
provider_slug: tierlistmaps-com
slug: tierlistmaps-com-agentic-access
source_filename: tierlistmaps-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/tierlistmaps-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 3\n    acting: 9\n  by_consequence:\n    read: 3\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/presets\n  method: get\n  operationId: listPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/maps\n  method: post\n  operationId: createMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/from-preset\n  method: post\n  operationId: createFromPreset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}\n  method: get\n  operationId: getMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/maps/{id}\n  method: patch\n  operationId: updateMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/maps/{id}/items\n  method: post\n  operationId: addItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/items\n  method: patch\n  operationId: updateItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/items\n  method: delete\n  operationId: removeItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/layout\n  method: put\n  operationId: setLayout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/levels\n  method: put\n  operationId: setLevels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/images\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/maps/{id}/png\n  method: get\n  operationId: exportPng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tierlistmaps-com/agentic-access/tierlistmaps-com-agentic-access.yml
summary_line: 12 operations · 9 acting
tags:
- Company
- Free
- Tier Lists
- Maps
---
