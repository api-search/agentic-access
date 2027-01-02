---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: scribetoany-com-files-api-openapi.yml
  format: yaml
  label: ScribeToAny Files API
  slug: scribetoany-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-files-api-openapi.yml
- filename: scribetoany-com-me-api-openapi.yml
  format: yaml
  label: ScribeToAny Me API
  slug: scribetoany-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-me-api-openapi.yml
- filename: scribetoany-com-transcriptions-api-openapi.yml
  format: yaml
  label: ScribeToAny Transcriptions API
  slug: scribetoany-com-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-transcriptions-api-openapi.yml
- filename: scribetoany-com-usage-api-openapi.yml
  format: yaml
  label: ScribeToAny Usage API
  slug: scribetoany-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scribetoany-com/openapi/scribetoany-com-usage-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScribeToAny Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'ScribeToAny exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScribeToAny
provider_slug: scribetoany-com
slug: scribetoany-com-agentic-access
source_filename: scribetoany-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scribetoany-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions\n  method: get\n  operationId: listTranscriptions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions\n  method: post\n  operationId: transcribeLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transcriptions/{id}\n  method: get\n  operationId: getTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcriptions/{id}/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: createUpload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{fileId}/transcribe\n  method: post\n  operationId: startFileTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scribetoany-com/agentic-access/scribetoany-com-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Transcription
- Translation
- Audio
---
