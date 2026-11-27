---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 12
api_specs:
- filename: mistral-agents-api-openapi.yml
  format: yaml
  label: Mistral AI Agents API
  slug: mistral-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-agents-api-openapi.yml
- filename: mistral-audio-api-openapi.yml
  format: yaml
  label: Mistral AI Audio API
  slug: mistral-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-audio-api-openapi.yml
- filename: mistral-batch-jobs-api-openapi.yml
  format: yaml
  label: Mistral AI Batch Jobs API
  slug: mistral-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-batch-jobs-api-openapi.yml
- filename: mistral-embeddings-api-openapi.yml
  format: yaml
  label: Mistral AI Embeddings API
  slug: mistral-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-embeddings-api-openapi.yml
- filename: mistral-files-api-openapi.yml
  format: yaml
  label: Mistral AI Files API
  slug: mistral-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-files-api-openapi.yml
- filename: mistral-fim-api-openapi.yml
  format: yaml
  label: Mistral AI FIM API
  slug: mistral-fim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-fim-api-openapi.yml
- filename: mistral-fine-tuning-jobs-api-openapi.yml
  format: yaml
  label: Mistral AI Fine-Tuning Jobs API
  slug: mistral-fine-tuning-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-fine-tuning-jobs-api-openapi.yml
- filename: mistral-models-api-openapi.yml
  format: yaml
  label: Mistral AI Models API
  slug: mistral-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-models-api-openapi.yml
- filename: mistral-moderation-api-openapi.yml
  format: yaml
  label: Mistral AI Moderation API
  slug: mistral-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-moderation-api-openapi.yml
- filename: mistral-ocr-api-openapi.yml
  format: yaml
  label: Mistral AI OCR API
  slug: mistral-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-ocr-api-openapi.yml
- filename: mistral-chat-completions-api-openapi.yml
  format: yaml
  label: Mistral AI Chat Completions API
  slug: mistral-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-chat-completions-api-openapi.yml
- filename: mistral-training-jobs-api-openapi.yml
  format: yaml
  label: Mistral AI Training Jobs API
  slug: mistral-training-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-training-jobs-api-openapi.yml
- filename: mistral-embeddings-api-openapi.yml
  format: yaml
  label: Mistral Embeddings API
  slug: mistral-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-embeddings-api-openapi.yml
- filename: mistral-moderation-api-openapi.yml
  format: yaml
  label: Mistral Moderation API
  slug: mistral-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mistral/openapi/mistral-moderation-api-openapi.yml
consequence_counts:
  read: 12
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mistral AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Mistral AI exposes 33 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mistral AI
provider_slug: mistral
slug: mistral-agentic-access
source_filename: mistral-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/mistral-agents-api-openapi.yml, openapi/mistral-audio-api-openapi.yml, openapi/mistral-batch-jobs-api-openapi.yml,\n  openapi/mistral-chat-completions-api-openapi.yml, openapi/mistral-embeddings-api-openapi.yml,\n  openapi/mistral-files-api-openapi.yml, openapi/mistral-fim-api-openapi.yml, openapi/mistral-fine-tuning-jobs-api-openapi.yml,\n  openapi/mistral-models-api-openapi.yml, openapi/mistral-moderation-api-openapi.yml, openapi/mistral-ocr-api-openapi.yml,\n  openapi/mistral-training-jobs-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 21\n    connected: 12\n  by_consequence:\n    write: 21\n    read: 12\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /agents/completions\n  method: post\n  operationId: createAgentCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/jobs\n  method: get\n  operationId: listBatchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/jobs\n  method: post\n  operationId:\
  \ createBatchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/jobs/{job_id}\n  method: get\n  operationId: getBatchJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelBatchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /embeddings\n  method: post\n  operationId: createEmbedding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{file_id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{file_id}/content\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{file_id}/url\n  method: get\n  operationId: getFileSignedUrl\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fim/completions\n  method: post\n  operationId: createFimCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fine_tuning/jobs\n  method: get\n  operationId: listFineTuningJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fine_tuning/jobs\n  method: post\n  operationId: createFineTuningJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /fine_tuning/jobs/{job_id}\n  method: get\n  operationId: getFineTuningJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fine_tuning/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelFineTuningJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fine_tuning/jobs/{job_id}/start\n  method: post\n  operationId: startFineTuningJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model_id}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{model_id}\n  method: patch\n  operationId: updateModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{model_id}\n  method: delete\n  operationId: deleteModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{model_id}/archive\n  method: post\n  operationId: archiveModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{model_id}/unarchive\n  method: post\n  operationId: unarchiveModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /moderations\n  method: post\n  operationId: createModeration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/moderations\n  method: post\n  operationId: createChatModeration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocr\n  method: post\n  operationId: processDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forge/training/jobs\n  method: post\n  operationId: createTrainingJob\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forge/training/jobs\n  method: get\n  operationId: listTrainingJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forge/training/jobs/{job_id}\n  method: get\n  operationId: getTrainingJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forge/training/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelTrainingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mistral/agentic-access/mistral-agentic-access.yml
summary_line: 33 operations · 21 acting
tags:
- Embeddings
- Machine Learning
- Agents
- OCR
- LLM
- Foundation Models
---
