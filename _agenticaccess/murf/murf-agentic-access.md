---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: murf-auth-api-openapi.yml
  format: yaml
  label: Murf Auth API
  slug: murf-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-auth-api-openapi.yml
- filename: murf-jobs-api-openapi.yml
  format: yaml
  label: Murf Jobs API
  slug: murf-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-jobs-api-openapi.yml
- filename: murf-languages-api-openapi.yml
  format: yaml
  label: Murf Languages API
  slug: murf-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-languages-api-openapi.yml
- filename: murf-projects-api-openapi.yml
  format: yaml
  label: Murf Projects API
  slug: murf-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-projects-api-openapi.yml
- filename: murf-text-api-openapi.yml
  format: yaml
  label: Murf Text API
  slug: murf-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-api-openapi.yml
- filename: murf-voicechanger-api-openapi.yml
  format: yaml
  label: Murf Voice Changer API
  slug: murf-voicechanger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicechanger-api-openapi.yml
- filename: murf-voicecloning-api-openapi.yml
  format: yaml
  label: Murf Voice Cloning API
  slug: murf-voicecloning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-voicecloning-api-openapi.yml
- filename: murf-speech-to-text-api-openapi.yml
  format: yaml
  label: Murf Speech To Text API
  slug: murf-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-speech-to-text-api-openapi.yml
- filename: murf-text-to-speech-api-openapi.yml
  format: yaml
  label: Murf Text To Speech API
  slug: murf-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murf/openapi/murf-text-to-speech-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Murf Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Murf exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Murf
provider_slug: murf
slug: murf-agentic-access
source_filename: murf-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/murf-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/speech/stream\n  method: post\n  operationId: stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speech/generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speech/voices\n  method: get\n  operationId: get-voices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voice-changer/convert\n  method: post\n  operationId: convert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/text/translate\n  method: post\n  operationId: translate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/token\n  method: get\n  operationId: generate-token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/murfdub/list-destination-languages\n  method: get\n  operationId: list-destination-languages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/murfdub/list-source-languages\n  method: get\n  operationId: list-source-languages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/murfdub/jobs/create\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/murfdub/jobs/create-with-project-id\n  method: post\n  operationId: create-with-project-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/murfdub/jobs/{job_id}/status\n  method: get\n  operationId: get-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/murfdub/projects/create\n  method: post\n  operationId: create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/murfdub/projects/list\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/murfdub/projects/{project_id}/update\n  method: put\n  operationId: update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/murf/agentic-access/murf-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Artificial Intelligence
- Voice
- Text-to-Speech
- Voiceover
- Dubbing
- Audio
- Real-Time
---
