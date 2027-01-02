---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: arpeggi-labs-stem-splitter-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Stem Splitter API
  slug: arpeggi-labs-stem-splitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-stem-splitter-api-openapi.yml
- filename: arpeggi-labs-vocal-separation-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Vocal Separation API
  slug: arpeggi-labs-vocal-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-vocal-separation-api-openapi.yml
- filename: arpeggi-labs-voice-blender-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Blender API
  slug: arpeggi-labs-voice-blender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-blender-api-openapi.yml
- filename: arpeggi-labs-voice-conversion-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Conversion API
  slug: arpeggi-labs-voice-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-conversion-api-openapi.yml
- filename: arpeggi-labs-voice-models-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Models API
  slug: arpeggi-labs-voice-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-models-api-openapi.yml
consequence_counts:
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arpeggi Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Arpeggi Labs exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arpeggi Labs
provider_slug: arpeggi-labs
slug: arpeggi-labs-agentic-access
source_filename: arpeggi-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/arpeggi-labs-stem-splitter-api-openapi.yml, openapi/arpeggi-labs-vocal-separation-api-openapi.yml,\n  openapi/arpeggi-labs-voice-blender-api-openapi.yml, openapi/arpeggi-labs-voice-conversion-api-openapi.yml,\n  openapi/arpeggi-labs-voice-models-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 4\n    connected: 10\n  by_consequence:\n    write: 4\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /stem-splits\n  method: post\n  operationId: createStemSplit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stem-splits\n  method: get\n  operationId: listStemSplits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stem-splits/{id}\n  method: get\n  operationId: getStemSplit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vocal-separations\n  method: post\n  operationId: createVocalSeparation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vocal-separations\n  method: get\n  operationId: listVocalSeparations\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vocal-separations/{id}\n  method: get\n  operationId: getVocalSeparation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-blender\n  method: post\n  operationId: createVoiceBlend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /voice-blender\n  method: get\n  operationId: listVoiceBlends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-blender/{id}\n  method: get\n  operationId: getVoiceBlend\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-conversions\n  method: post\n  operationId: createVoiceConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /voice-conversions\n  method: get\n  operationId: listVoiceConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-conversions/{id}\n  method: get\n  operationId: getVoiceConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-models\n  method: get\n  operationId: listVoiceModels\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /voice-models/{id}\n  method: get\n  operationId: getVoiceModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arpeggi-labs/agentic-access/arpeggi-labs-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Company
- Music
- Audio
- Artificial Intelligence
- Voice
- Machine Learning
- Generative AI
- Media
---
