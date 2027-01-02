---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 9
api_specs:
- filename: soundza-com-generations-api-openapi.yml
  format: yaml
  label: Soundza Generations API
  slug: soundza-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-generations-api-openapi.yml
- filename: soundza-com-music-api-openapi.yml
  format: yaml
  label: Soundza Music API
  slug: soundza-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-music-api-openapi.yml
- filename: soundza-com-packs-api-openapi.yml
  format: yaml
  label: Soundza Packs API
  slug: soundza-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-packs-api-openapi.yml
- filename: soundza-com-removals-api-openapi.yml
  format: yaml
  label: Soundza Removals API
  slug: soundza-com-removals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-removals-api-openapi.yml
- filename: soundza-com-sounds-api-openapi.yml
  format: yaml
  label: Soundza Sounds API
  slug: soundza-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-sounds-api-openapi.yml
- filename: soundza-com-uploads-api-openapi.yml
  format: yaml
  label: Soundza Uploads API
  slug: soundza-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-uploads-api-openapi.yml
- filename: soundza-com-variations-api-openapi.yml
  format: yaml
  label: Soundza Variations API
  slug: soundza-com-variations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soundza-com/openapi/soundza-com-variations-api-openapi.yml
consequence_counts:
  read: 9
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Soundza Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Soundza exposes 16 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Soundza
provider_slug: soundza-com
slug: soundza-com-agentic-access
source_filename: soundza-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/soundza-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 9\n    acting: 7\n  by_consequence:\n    read: 9\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /sounds/search\n  method: get\n  operationId: searchSounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{id}\n  method: get\n  operationId: getSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds/{id}\n  method: patch\n  operationId:\
  \ editSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sounds/{id}\n  method: delete\n  operationId: takeDownSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sounds/{id}/file\n  method: get\n  operationId: downloadSound\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packs\n  method: get\n  operationId: searchPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packs/{id}\n  method: get\n  operationId: getPack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /removals\n  method: get\n  operationId: listRemovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generations\n  method: post\n  operationId: createGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations/{id}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /music\n  method: post\n  operationId: createMusic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /music/{id}\n  method: get\n  operationId: getMusic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: get\n  operationId: listUploads\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sounds\n  method: post\n  operationId: createSound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /variations\n  method: post\n  operationId: createVariation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/soundza-com/agentic-access/soundza-com-agentic-access.yml
summary_line: 16 operations · 7 acting
tags:
- Audio
- Free
- Royalty-Free
- Sound Effects
- Music Loops
- Sample Packs
---
