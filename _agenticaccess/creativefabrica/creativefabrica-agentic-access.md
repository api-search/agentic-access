---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: creativefabrica-generations-api-openapi.yml
  format: yaml
  label: Creative Fabrica Generations API
  slug: creativefabrica-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-generations-api-openapi.yml
- filename: creativefabrica-models-api-openapi.yml
  format: yaml
  label: Creative Fabrica Models API
  slug: creativefabrica-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-models-api-openapi.yml
- filename: creativefabrica-presets-api-openapi.yml
  format: yaml
  label: Creative Fabrica Presets API
  slug: creativefabrica-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-presets-api-openapi.yml
- filename: creativefabrica-voices-api-openapi.yml
  format: yaml
  label: Creative Fabrica Voices API
  slug: creativefabrica-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creativefabrica/openapi/creativefabrica-voices-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Creative Fabrica Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Creative Fabrica exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Creative Fabrica
provider_slug: creativefabrica
slug: creativefabrica-agentic-access
source_filename: creativefabrica-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/creativefabrica-generations-api-openapi.yml, openapi/creativefabrica-models-api-openapi.yml,\n  openapi/creativefabrica-presets-api-openapi.yml, openapi/creativefabrica-voices-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 2\n    connected: 8\n  by_consequence:\n    write: 2\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/generations\n  method: post\n  operationId: createGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/generations\n  method: get\n  operationId: listGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generations/{generationId}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model}/cost\n  method: post\n  operationId: calculateModelCost\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/presets\n  method: get\n  operationId: listPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/presets/{presetId}\n  method: get\n  operationId: getPreset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/presets/{presetId}/generations\n  method: post\n  operationId: createPresetGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voiceCatalog}\n  method: get\n  operationId: listVoices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/creativefabrica/agentic-access/creativefabrica-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- Creative Marketplace
- Digital Assets
- Fonts
- Graphics
- Print on Demand
- Embroidery
- Design Tools
- Subscription Service
- Amsterdam
---
