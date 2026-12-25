---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 20
api_specs:
- filename: magnitude-anthropic-api-openapi.yml
  format: yaml
  label: Magnitude Anthropic API
  slug: magnitude-anthropic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-anthropic-api-openapi.yml
- filename: magnitude-candidates-api-openapi.yml
  format: yaml
  label: Magnitude Candidates API
  slug: magnitude-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-candidates-api-openapi.yml
- filename: magnitude-chat-api-openapi.yml
  format: yaml
  label: Magnitude Chat API
  slug: magnitude-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-chat-api-openapi.yml
- filename: magnitude-downloads-api-openapi.yml
  format: yaml
  label: Magnitude Downloads API
  slug: magnitude-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-downloads-api-openapi.yml
- filename: magnitude-explore-api-openapi.yml
  format: yaml
  label: Magnitude Explore API
  slug: magnitude-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-explore-api-openapi.yml
- filename: magnitude-hugging-face-api-openapi.yml
  format: yaml
  label: Magnitude Hugging Face API
  slug: magnitude-hugging-face-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-hugging-face-api-openapi.yml
- filename: magnitude-inference-api-openapi.yml
  format: yaml
  label: Magnitude Inference API
  slug: magnitude-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-inference-api-openapi.yml
- filename: magnitude-local-models-api-openapi.yml
  format: yaml
  label: Magnitude Local Models API
  slug: magnitude-local-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-local-models-api-openapi.yml
- filename: magnitude-models-api-openapi.yml
  format: yaml
  label: Magnitude Models API
  slug: magnitude-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-models-api-openapi.yml
- filename: magnitude-system-api-openapi.yml
  format: yaml
  label: Magnitude System API
  slug: magnitude-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magnitude/openapi/magnitude-system-api-openapi.yml
consequence_counts:
  read: 20
  safety-critical: 1
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Magnitude Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/instances/{instance_id}/stop
operation_count: 44
overview: 'Magnitude exposes 44 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 23 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Magnitude
provider_slug: magnitude
slug: magnitude-agentic-access
source_filename: magnitude-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/magnitude-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 24\n    connected: 20\n  by_consequence:\n    write: 23\n    read: 20\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /anthropic/v1/messages\n  method: post\n  operationId: createAnthropicMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/v1/messages/count_tokens\n  method: post\n  operationId: countAnthropicMessageTokens\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/candidates/contexts\n  method: post\n  operationId: listContextCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/candidates/drafters\n  method: post\n  operationId: listDrafterCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/candidates/inspect\n  method: post\n  operationId: inspectModelCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/candidates/inspect/stream\n  method: post\n  operationId: streamModelCandidateInspection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/templates/apply\n  method: post\n  operationId: applyChatTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/downloads\n  method: get\n  operationId: listModelDownloads\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/downloads\n  method: post\n  operationId: startModelDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/downloads/{download_id}/acknowledge-failure\n  method: post\n  operationId: acknowledgeModelDownloadFailure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/downloads/{download_id}/cancel\n  method: post\n  operationId: cancelModelDownload\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: watchInferenceEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/explore\n  method: get\n  operationId: getExplore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware\n  method: get\n  operationId: getHardware\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware/devices\n  method: get\n  operationId: getHardwareDevices\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware/devices\n  method: put\n  operationId: setHardwareDevices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/hardware/memory-limits\n  method: get\n  operationId: getHardwareMemoryLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/hardware/memory-limits\n  method: put\n  operationId: setHardwareMemoryLimits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/instances\n  method: get\n  operationId: getModelInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/instances\n  method: post\n  operationId: ensureModelInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/instances/{instance_id}\n  method: get\n  operationId: getModelInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/instances/{instance_id}/stop\n  method: post\n  operationId: stopModelInstance\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/local-models\n  method: get\n  operationId: listLocalModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local-models/configuration\n  method: get\n  operationId: getLocalModelsConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/local-models/configuration\n  method: put\n  operationId: configureLocalModels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/local-models/drafters/prune\n  method: post\n  operationId: pruneLocalDrafters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/local-models/refresh\n  method: post\n  operationId: refreshLocalModels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/local-models/{model_id}/files\n  method: delete\n  operationId: removeLocalModelFiles\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/model-assessments\n  method: get\n  operationId: getModelAssessments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/model-assessments/candidates\n  method: post\n  operationId: assessModelCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/model-store\n  method: get\n  operationId: getModelStore\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/model-store\n  method: put\n  operationId: setModelStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/models/{model_id}/load-plan\n  method: post\n  operationId: previewModelLoad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models/{model_id}/properties\n  method: post\n  operationId: getModelProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/residency/idle-timeout\n  method: get\n  operationId: getModelIdleTimeout\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/residency/idle-timeout\n  method: put\n  operationId: setModelIdleTimeout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/hugging-face/check\n  method: post\n  operationId: checkHuggingFaceRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/hugging-face/credential\n  method: put\n  operationId: configureHuggingFaceCredential\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/hugging-face/resolve\n  method: post\n  operationId: resolveHuggingFaceRepository\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sources/hugging-face/search\n  method: post\n  operationId: searchHuggingFaceModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listServableModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/magnitude/agentic-access/magnitude-agentic-access.yml
summary_line: 44 operations · 24 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Local Inference
- Open Source
- Large Language Models
- Developer Tools
- CLI
- OpenAI Compatible
---
