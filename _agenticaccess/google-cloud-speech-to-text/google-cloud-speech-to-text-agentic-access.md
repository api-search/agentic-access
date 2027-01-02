---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: google-cloud-speech-to-text-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Speech-To-Text Operations API
  slug: google-cloud-speech-to-text-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-speech-to-text/openapi/google-cloud-speech-to-text-operations-api-openapi.yml
- filename: google-cloud-speech-to-text-speech-api-openapi.yml
  format: yaml
  label: Google Cloud Speech-To-Text Speech API
  slug: google-cloud-speech-to-text-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-speech-to-text/openapi/google-cloud-speech-to-text-speech-api-openapi.yml
- filename: google-cloud-speech-to-text-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Speech-To-Text Cloud Speech To Text Projects API
  slug: google-cloud-speech-to-text-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-speech-to-text/openapi/google-cloud-speech-to-text-projects-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Speech-To-Text Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Google Cloud Speech-To-Text exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Speech-To-Text
provider_slug: google-cloud-speech-to-text
slug: google-cloud-speech-to-text-agentic-access
source_filename: google-cloud-speech-to-text-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-speech-to-text-operations-api-openapi.yml, openapi/google-cloud-speech-to-text-projects-api-openapi.yml,\n  openapi/google-cloud-speech-to-text-speech-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/operations\n  method: get\n  operationId: speech.operations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/{operationsId}\n\
  \  method: get\n  operationId: speech.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/phraseSets/{phraseSetsId}\n  method: delete\n  operationId: speech.projects.locations.phraseSets.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/phraseSets/{phraseSetsId}\n  method: patch\n  operationId: speech.projects.locations.phraseSets.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/phraseSets/{phraseSetsId}\n  method: get\n  operationId: speech.projects.locations.phraseSets.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/phraseSets\n  method: get\n  operationId: speech.projects.locations.phraseSets.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/projects/{projectsId}/locations/{locationsId}/phraseSets\n  method: post\n  operationId: speech.projects.locations.phraseSets.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/customClasses/{customClassesId}\n  method: patch\n  operationId: speech.projects.locations.customClasses.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/projects/{projectsId}/locations/{locationsId}/customClasses/{customClassesId}\n  method: get\n  operationId: speech.projects.locations.customClasses.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/customClasses/{customClassesId}\n  method: delete\n  operationId: speech.projects.locations.customClasses.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/customClasses\n  method: get\n  operationId: speech.projects.locations.customClasses.list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/customClasses\n  method: post\n  operationId: speech.projects.locations.customClasses.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speech:recognize\n  method: post\n  operationId: speech.speech.recognize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speech:longrunningrecognize\n  method: post\n  operationId: speech.speech.longrunningrecognize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-speech-to-text/agentic-access/google-cloud-speech-to-text-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Audio Processing
- Google Cloud
- Machine Learning
- Speech Recognition
- Transcription
---
