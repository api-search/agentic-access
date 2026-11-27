---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 17
api_specs:
- filename: cohere-chat-api-openapi.yml
  format: yaml
  label: Cohere Chat API
  slug: chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-chat-api-openapi.yml
- filename: cohere-embed-api-openapi.yml
  format: yaml
  label: Cohere Embed API
  slug: embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-embed-api-openapi.yml
- filename: cohere-rerank-api-openapi.yml
  format: yaml
  label: Cohere Rerank API
  slug: rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-rerank-api-openapi.yml
- filename: cohere-classify-api-openapi.yml
  format: yaml
  label: Cohere Classify API
  slug: classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-classify-api-openapi.yml
- filename: cohere-datasets-api-openapi.yml
  format: yaml
  label: Cohere Datasets API
  slug: datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-datasets-api-openapi.yml
- filename: cohere-models-api-openapi.yml
  format: yaml
  label: Cohere Models API
  slug: models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-models-api-openapi.yml
- filename: cohere-tokenize-api-openapi.yml
  format: yaml
  label: Cohere Tokenize API
  slug: tokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-tokenize-api-openapi.yml
- filename: cohere-detokenize-api-openapi.yml
  format: yaml
  label: Cohere Detokenize API
  slug: detokenize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-detokenize-api-openapi.yml
- filename: cohere-batches-api-openapi.yml
  format: yaml
  label: Cohere Batches API
  slug: cohere-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-batches-api-openapi.yml
- filename: cohere-check-api-key-api-openapi.yml
  format: yaml
  label: Cohere Check Api Key API
  slug: cohere-check-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-check-api-key-api-openapi.yml
- filename: cohere-connectors-api-openapi.yml
  format: yaml
  label: Cohere Connectors API
  slug: cohere-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-connectors-api-openapi.yml
- filename: cohere-embedjobs-api-openapi.yml
  format: yaml
  label: Cohere Embed Jobs API
  slug: cohere-embedjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-embedjobs-api-openapi.yml
- filename: cohere-finetuning-api-openapi.yml
  format: yaml
  label: Cohere /finetuning API
  slug: cohere-finetuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-finetuning-api-openapi.yml
- filename: cohere-generate-api-openapi.yml
  format: yaml
  label: Cohere Generate API
  slug: cohere-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-generate-api-openapi.yml
- filename: cohere-parse-api-openapi.yml
  format: yaml
  label: Cohere Parse API
  slug: cohere-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-parse-api-openapi.yml
- filename: cohere-summarize-api-openapi.yml
  format: yaml
  label: Cohere Summarize API
  slug: cohere-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-summarize-api-openapi.yml
- filename: cohere-transcriptions-api-openapi.yml
  format: yaml
  label: Cohere Transcriptions API
  slug: cohere-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cohere/openapi/cohere-transcriptions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cohere Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/finetuning/finetuned-models
operation_count: 44
overview: 'Cohere exposes 44 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 26 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cohere
provider_slug: cohere
slug: cohere-agentic-access
source_filename: cohere-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cohere-batches-api-openapi.yml, openapi/cohere-chat-api-openapi.yml, openapi/cohere-check-api-key-api-openapi.yml,\n  openapi/cohere-classify-api-openapi.yml, openapi/cohere-connectors-api-openapi.yml, openapi/cohere-datasets-api-openapi.yml,\n  openapi/cohere-detokenize-api-openapi.yml, openapi/cohere-embed-api-openapi.yml, openapi/cohere-embed-jobs-api-openapi.yml,\n  openapi/cohere-embedjobs-api-openapi.yml, openapi/cohere-finetuning-api-openapi.yml, openapi/cohere-generate-api-openapi.yml,\n  openapi/cohere-models-api-openapi.yml, openapi/cohere-parse-api-openapi.yml, openapi/cohere-rerank-api-openapi.yml,\n  openapi/cohere-summarize-api-openapi.yml, openapi/cohere-tokenize-api-openapi.yml, openapi/cohere-transcriptions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    acting: 27\n    connected: 17\n  by_consequence:\n    write: 26\n    read: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/batches\n  method: post\n  operationId: batches_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/batches\n  method: get\n  operationId: batches_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/batches/{id}\n  method: get\n  operationId: batches_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/batches/{id}:cancel\n  method: post\n  operationId: batches_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chat\n  method: post\n  operationId: chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chat/stream\n  method: post\n  operationId: chatStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/check-api-key\n  method: post\n  operationId: checkAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/classify\n  method: post\n  operationId: classify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connectors\n  method: get\n  operationId: connectors_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connectors\n\
  \  method: post\n  operationId: connectors_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connectors/{id}\n  method: get\n  operationId: connectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connectors/{id}\n  method: patch\n  operationId: connectors_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connectors/{id}\n  method: delete\n  operationId: connectors_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connectors/{id}/oauth/authorize\n  method: post\n  operationId: connectors_oAuthAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n  method: post\n  operationId: createDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n\
  \  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{id}\n  method: delete\n  operationId: deleteDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/usage\n  method: get\n  operationId: getDatasetUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/detokenize\n\
  \  method: post\n  operationId: detokenize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/embed\n  method: post\n  operationId: embed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed-jobs\n  method: post\n  operationId: createEmbedJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/embed-jobs\n  method: get\n  operationId: listEmbedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embed-jobs/{id}\n  method: get\n  operationId: getEmbedJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embed-jobs/{id}/cancel\n  method: post\n  operationId: cancelEmbedJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed-jobs\n  method: post\n  operationId: embedJobs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed-jobs\n  method: get\n  operationId: embedJobs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embed-jobs/{id}\n  method: get\n  operationId: embedJobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embed-jobs/{id}/cancel\n  method: post\n  operationId: embedJobs_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finetuning/finetuned-models\n  method: get\n  operationId:\
  \ finetuning_ListFinetunedModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finetuning/finetuned-models\n  method: post\n  operationId: finetuning_CreateFinetunedModel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finetuning/finetuned-models/{id}\n  method: patch\n  operationId: finetuning_UpdateFinetunedModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/finetuning/finetuned-models/{id}\n  method: get\n  operationId: finetuning_GetFinetunedModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finetuning/finetuned-models/{id}\n  method: delete\n  operationId: finetuning_DeleteFinetunedModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finetuning/finetuned-models/{finetuned_model_id}/events\n  method: get\n  operationId: finetuning_ListEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finetuning/finetuned-models/{finetuned_model_id}/training-step-metrics\n  method:\
  \ get\n  operationId: finetuning_ListTrainingStepMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generate\n  method: post\n  operationId: generate_stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/parse\n  method:\
  \ post\n  operationId: v2_parse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/rerank\n  method: post\n  operationId: rerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/summarize\n  method: post\n  operationId: summarize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tokenize\n\
  \  method: post\n  operationId: tokenize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/audio/transcriptions\n  method: post\n  operationId: transcriptions_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cohere/agentic-access/cohere-agentic-access.yml
summary_line: 44 operations · 27 acting
tags:
- Artificial Intelligence
- Natural Language Processing
- Embeddings
- Vector Search
- LLM
- Canada
- Foundation Models
---
