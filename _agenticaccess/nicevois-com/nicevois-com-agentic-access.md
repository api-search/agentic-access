---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: nicevois-com-account-api-openapi.yml
  format: yaml
  label: NiceVois Account API
  slug: nicevois-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-account-api-openapi.yml
- filename: nicevois-com-conversion-api-openapi.yml
  format: yaml
  label: NiceVois Conversion API
  slug: nicevois-com-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-conversion-api-openapi.yml
- filename: nicevois-com-discovery-api-openapi.yml
  format: yaml
  label: NiceVois Discovery API
  slug: nicevois-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-discovery-api-openapi.yml
- filename: nicevois-com-free-audio-tools-api-openapi.yml
  format: yaml
  label: NiceVois Free audio tools API
  slug: nicevois-com-free-audio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-free-audio-tools-api-openapi.yml
- filename: nicevois-com-training-api-openapi.yml
  format: yaml
  label: NiceVois Training API
  slug: nicevois-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nicevois-com/openapi/nicevois-com-training-api-openapi.yml
consequence_counts:
  read: 10
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NiceVois Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'NiceVois exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NiceVois
provider_slug: nicevois-com
slug: nicevois-com-agentic-access
source_filename: nicevois-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nicevois-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/v1/capabilities\n  method: get\n  operationId: getTrainingRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/audio-tools\n  method: get\n  operationId: listFreeAudioTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/agent/v1/audio-jobs\n  method: post\n  operationId: createAudioJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/audio-jobs/{jobId}\n  method: get\n  operationId: getFreeAudioJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/audio-jobs/{jobId}/stems/{stem}\n  method: get\n  operationId: downloadFreeAudioOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/account\n  method: get\n  operationId: getTrainingAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/quote\n  method: post\n  operationId: quoteTraining\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/jobs\n  method: get\n  operationId: listTrainingJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/jobs\n  method: post\n  operationId: createTrainingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/agent/v1/jobs/{jobId}\n  method: get\n  operationId: getTrainingJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/jobs/{jobId}/start\n  method: post\n  operationId: startTraining\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/conversion/capabilities\n  method: get\n  operationId: getConversionRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/voices\n  method: get\n  operationId: listVoiceModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/model-imports\n  method: post\n  operationId: createVoiceModelImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/conversions\n  method: post\n  operationId: createVoiceConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/v1/conversions/{conversionId}\n  method: get\n  operationId: getVoiceConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/agent/v1/conversions/{conversionId}/downloads\n  method: post\n  operationId: downloadVoiceConversionOutput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nicevois-com/agentic-access/nicevois-com-agentic-access.yml
summary_line: 17 operations · 7 acting
tags:
- Artificial Intelligence
- Voice
- Audio
- Machine Learning
- Software-as-a-Service
---
