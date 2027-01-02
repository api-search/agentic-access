---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 7
api_specs:
- filename: fileverity-com-analyses-api-openapi.yml
  format: yaml
  label: Fileverity Analyses API
  slug: fileverity-com-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-analyses-api-openapi.yml
- filename: fileverity-com-audio-api-openapi.yml
  format: yaml
  label: Fileverity Audio API
  slug: fileverity-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-audio-api-openapi.yml
- filename: fileverity-com-balance-api-openapi.yml
  format: yaml
  label: Fileverity Balance API
  slug: fileverity-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-balance-api-openapi.yml
- filename: fileverity-com-files-api-openapi.yml
  format: yaml
  label: Fileverity Files API
  slug: fileverity-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-files-api-openapi.yml
- filename: fileverity-com-images-api-openapi.yml
  format: yaml
  label: Fileverity Images API
  slug: fileverity-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-images-api-openapi.yml
- filename: fileverity-com-models-api-openapi.yml
  format: yaml
  label: Fileverity Models API
  slug: fileverity-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-models-api-openapi.yml
- filename: fileverity-com-text-api-openapi.yml
  format: yaml
  label: Fileverity Text API
  slug: fileverity-com-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fileverity-com/openapi/fileverity-com-text-api-openapi.yml
consequence_counts:
  read: 7
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fileverity Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Fileverity exposes 16 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fileverity
provider_slug: fileverity-com
slug: fileverity-com-agentic-access
source_filename: fileverity-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fileverity-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 9\n    connected: 7\n  by_consequence:\n    write: 9\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /files\n  method: post\n  operationId: createFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{id}\n  method: get\n  operationId: retrieveFile\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses\n  method: post\n  operationId: createAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses\n  method: get\n  operationId: listAnalyses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/{id}\n\
  \  method: get\n  operationId: retrieveAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/{id}/cancel\n  method: post\n  operationId: cancelAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/{id}/report.pdf\n  method: get\n  operationId: retrieveAnalysisReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n\
  \  method: get\n  operationId: retrieveBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model}\n  method: get\n  operationId: retrieveModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/detections\n  method: post\n  operationId: createImageDetection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/detections\n  method: post\n  operationId: createAudioDetection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /text/grammar\n  method: post\n  operationId: createGrammarCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /text/plagiarism\n  method: post\n  operationId: createPlagiarismCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /text/detections\n  method: post\n  operationId: createTextDetection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fileverity-com/agentic-access/fileverity-com-agentic-access.yml
summary_line: 16 operations · 9 acting
tags:
- Artificial Intelligence
- Verification
- Documents
- Image
- Audio
---
