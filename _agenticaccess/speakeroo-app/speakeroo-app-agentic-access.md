---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: speakeroo-app-filler-words-api-openapi.yml
  format: yaml
  label: Speakeroo Filler Words API
  slug: speakeroo-app-filler-words-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-filler-words-api-openapi.yml
- filename: speakeroo-app-me-api-openapi.yml
  format: yaml
  label: Speakeroo Me API
  slug: speakeroo-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-me-api-openapi.yml
- filename: speakeroo-app-pronunciations-api-openapi.yml
  format: yaml
  label: Speakeroo Pronunciations API
  slug: speakeroo-app-pronunciations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-pronunciations-api-openapi.yml
- filename: speakeroo-app-recordings-api-openapi.yml
  format: yaml
  label: Speakeroo Recordings API
  slug: speakeroo-app-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-recordings-api-openapi.yml
- filename: speakeroo-app-rubric-api-openapi.yml
  format: yaml
  label: Speakeroo Rubric API
  slug: speakeroo-app-rubric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-rubric-api-openapi.yml
- filename: speakeroo-app-sessions-api-openapi.yml
  format: yaml
  label: Speakeroo Sessions API
  slug: speakeroo-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-sessions-api-openapi.yml
- filename: speakeroo-app-topics-api-openapi.yml
  format: yaml
  label: Speakeroo Topics API
  slug: speakeroo-app-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-topics-api-openapi.yml
- filename: speakeroo-app-transcripts-api-openapi.yml
  format: yaml
  label: Speakeroo Transcripts API
  slug: speakeroo-app-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakeroo-app/openapi/speakeroo-app-transcripts-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Speakeroo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Speakeroo exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Speakeroo
provider_slug: speakeroo-app
slug: speakeroo-app-agentic-access
source_filename: speakeroo-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/speakeroo-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/filler-words\n  method: get\n  operationId: listFillerWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pronunciations/{word}\n  method: get\n\
  \  operationId: getPronunciation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recordings\n  method: post\n  operationId: analyzeRecording\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rubric\n  method: get\n  operationId: getRubric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}\n  method: get\n  operationId:\
  \ getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topics\n  method: get\n  operationId: listTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcripts/analyze\n  method: post\n  operationId: analyzeTranscript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcripts/refine\n  method: post\n  operationId: refineTranscript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/speakeroo-app/agentic-access/speakeroo-app-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Artificial Intelligence
- Speaking Coach
- English Learning
- Free
- Web App
---
