---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: tenstorrent-chat-completions-api-openapi.yml
  format: yaml
  label: Tenstorrent Chat Completions API
  slug: tenstorrent-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-chat-completions-api-openapi.yml
- filename: tenstorrent-embeddings-api-openapi.yml
  format: yaml
  label: Tenstorrent Embeddings API
  slug: tenstorrent-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-embeddings-api-openapi.yml
- filename: tenstorrent-health-api-openapi.yml
  format: yaml
  label: Tenstorrent Health API
  slug: tenstorrent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-health-api-openapi.yml
- filename: tenstorrent-images-api-openapi.yml
  format: yaml
  label: Tenstorrent Images API
  slug: tenstorrent-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-images-api-openapi.yml
- filename: tenstorrent-monitoring-api-openapi.yml
  format: yaml
  label: Tenstorrent Monitoring API
  slug: tenstorrent-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-monitoring-api-openapi.yml
- filename: tenstorrent-text-to-speech-processing-api-openapi.yml
  format: yaml
  label: Tenstorrent Text to speech processing API
  slug: tenstorrent-text-to-speech-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-text-to-speech-processing-api-openapi.yml
- filename: tenstorrent-video-api-openapi.yml
  format: yaml
  label: Tenstorrent Video API
  slug: tenstorrent-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenstorrent/openapi/tenstorrent-video-api-openapi.yml
consequence_counts:
  read: 8
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tenstorrent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Tenstorrent exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tenstorrent
provider_slug: tenstorrent
slug: tenstorrent-agentic-access
source_filename: tenstorrent-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/tenstorrent-tt-media-server-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 12\n    connected: 8\n  by_consequence:\n    write: 12\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/speech\n  method: post\n  operationId: createSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/generations\n  method: post\n  operationId: createImageGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/image-to-image\n\
  \  method: post\n  operationId: createImageToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/images/edits\n  method: post\n  operationId: createImageEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/generations\n  method: post\n  operationId: createVideoGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/videos/generations/i2v\n  method: post\n  operationId: createVideoI2VGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/generations/i2v/upload\n  method: post\n  operationId: createVideoI2VUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/generations/{job_id}\n  method: get\n  operationId: getVideoJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/videos/generations/{job_id}\n  method: delete\n  operationId: deleteVideoJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/jobs\n  method: get\n  operationId: listVideoJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/generations/{job_id}/download\n  method: get\n  operationId: downloadVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/generations/{job_id}/cancel\n  method: post\n  operationId: cancelVideoJob\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tt-liveness\n  method: get\n  operationId: livenessCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /max-session-count\n  method: get\n  operationId: getMaxSessionCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /max-session-count\n  method: post\n  operationId: setMaxSessionCount\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics\n  method: get\n  operationId: getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tenstorrent/agentic-access/tenstorrent-agentic-access.yml
summary_line: 20 operations · 12 acting
tags:
- AI Hardware
- RISC-V
- Accelerator
- Open Source
- Compilers
- MLIR
- PyTorch
- JAX
- SDK
- Data Center
- Analog
- Signal Processing
- Data Converters
- ASIC
---
