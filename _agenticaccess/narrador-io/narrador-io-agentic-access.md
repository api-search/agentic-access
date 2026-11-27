---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: narrador-io-account-api-openapi.yml
  format: yaml
  label: Narrador Account API
  slug: narrador-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-account-api-openapi.yml
- filename: narrador-io-narrador-files-api-openapi.yml
  format: yaml
  label: Narrador narrador files API
  slug: narrador-io-narrador-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-narrador-files-api-openapi.yml
- filename: narrador-io-narrador-x-api-openapi.yml
  format: yaml
  label: Narrador narrador X API
  slug: narrador-io-narrador-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/narrador-io/openapi/narrador-io-narrador-x-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Narrador Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Narrador exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Narrador
provider_slug: narrador-io
slug: narrador-io-agentic-access
source_filename: narrador-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/narrador-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voices\n  method: get\n  operationId: listFilesVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voices/{voiceId}/sample\n  method: get\n  operationId:\
  \ getVoiceSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/uploads\n  method: post\n  operationId: createFilesUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/generate\n  method: post\n  operationId: createFilesGenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/webhook-secret\n  method: get\n  operationId: getFilesWebhookSecret\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/jobs\n  method: post\n  operationId: createFilesJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/jobs/{jobId}\n  method: get\n  operationId: getFilesJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/jobs/{jobId}/result\n  method: get\n  operationId: getFilesJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x/voices\n  method: get\n  operationId: listXVoices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x/generations\n  method: post\n  operationId: createXGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/x/generations/{generationId}\n  method: get\n  operationId: getXGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/narrador-io/agentic-access/narrador-io-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Text-to-Speech
- Audio
- Video
- Document Conversion
- X Posts
---
