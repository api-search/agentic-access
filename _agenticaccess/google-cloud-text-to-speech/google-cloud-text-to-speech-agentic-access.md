---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: google-cloud-text-to-speech-voices-api-openapi.yml
  format: yaml
  label: Google Cloud Text-To-Speech Voices API
  slug: google-cloud-text-to-speech-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-text-to-speech/openapi/google-cloud-text-to-speech-voices-api-openapi.yml
- filename: google-cloud-text-to-speech-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Text-To-Speech Cloud Text To Speech Operations API
  slug: google-cloud-text-to-speech-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-text-to-speech/openapi/google-cloud-text-to-speech-operations-api-openapi.yml
- filename: google-cloud-text-to-speech-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Text-To-Speech Cloud Text To Speech Projects API
  slug: google-cloud-text-to-speech-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-text-to-speech/openapi/google-cloud-text-to-speech-projects-api-openapi.yml
- filename: google-cloud-text-to-speech-text-api-openapi.yml
  format: yaml
  label: Google Cloud Text-To-Speech Cloud Text To Speech Text API
  slug: google-cloud-text-to-speech-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-text-to-speech/openapi/google-cloud-text-to-speech-text-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Text-To-Speech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Google Cloud Text-To-Speech exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Text-To-Speech
provider_slug: google-cloud-text-to-speech
slug: google-cloud-text-to-speech-agentic-access
source_filename: google-cloud-text-to-speech-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-text-to-speech-operations-api-openapi.yml, openapi/google-cloud-text-to-speech-projects-api-openapi.yml,\n  openapi/google-cloud-text-to-speech-text-api-openapi.yml, openapi/google-cloud-text-to-speech-voices-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 4\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/operations/{operationsId}:cancel\n  method: post\n  operationId: texttospeech.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/{operationsId}\n  method: delete\n  operationId: texttospeech.operations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}:synthesizeLongAudio\n  method: post\n  operationId: texttospeech.projects.locations.synthesizeLongAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations\n  method: get\n  operationId: texttospeech.projects.locations.operations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: get\n  operationId: texttospeech.projects.locations.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/text:synthesize\n  method: post\n  operationId: texttospeech.text.synthesize\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices\n  method: get\n  operationId: texttospeech.voices.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-text-to-speech/agentic-access/google-cloud-text-to-speech-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Audio
- Google Cloud
- Machine Learning
- Speech Synthesis
- Text-to-Speech
---
