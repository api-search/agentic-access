---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 14
api_specs:
- filename: jina-ai-reader-api-openapi.yml
  format: yaml
  label: Jina AI Reader API
  slug: jina-ai-reader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-reader-api-openapi.yml
- filename: jina-ai-batch-embeddings-api-openapi.yml
  format: yaml
  label: Jina AI Batch Embeddings API
  slug: jina-ai-batch-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-batch-embeddings-api-openapi.yml
- filename: jina-ai-generative-models-api-openapi.yml
  format: yaml
  label: Jina AI Generative Models API
  slug: jina-ai-generative-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-generative-models-api-openapi.yml
- filename: jina-ai-model-list-api-openapi.yml
  format: yaml
  label: Jina AI Model List API
  slug: jina-ai-model-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-model-list-api-openapi.yml
- filename: jina-ai-search-api-openapi.yml
  format: yaml
  label: Jina AI Search API
  slug: jina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-search-api-openapi.yml
- filename: jina-ai-search-foundation-models-api-openapi.yml
  format: yaml
  label: Jina AI Search Foundation Models API
  slug: jina-ai-search-foundation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jina-ai/openapi/jina-ai-search-foundation-models-api-openapi.yml
consequence_counts:
  read: 14
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jina AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Jina AI exposes 24 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jina AI
provider_slug: jina-ai
slug: jina-ai-agentic-access
source_filename: jina-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/jina-ai-batch-api-openapi.yml, openapi/jina-ai-batch-embeddings-api-openapi.yml,\n  openapi/jina-ai-embeddings-api-openapi.yml, openapi/jina-ai-generative-models-api-openapi.yml,\n  openapi/jina-ai-model-list-api-openapi.yml, openapi/jina-ai-reader-api-openapi.yml, openapi/jina-ai-reranker-api-openapi.yml,\n  openapi/jina-ai-search-api-openapi.yml, openapi/jina-ai-search-foundation-models-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 10\n    connected: 14\n  by_consequence:\n    write: 10\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /batch/embeddings\n  method: post\n  operationId: submitBatchEmbeddings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/{batch_id}\n  method: get\n  operationId: getBatchJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{batch_id}\n  method: delete\n  operationId: cancelBatchJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/{batch_id}/output\n  method: get\n  operationId: getBatchOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{batch_id}/errors\n  method: get\n  operationId: getBatchErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/embeddings\n  method: post\n  operationId: create_batch_job_v1_batch_embeddings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/{batch_id}\n  method: get\n  operationId: get_batch_status_v1_batch__batch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/{batch_id}\n  method: delete\n  operationId: cancel_batch_job_v1_batch__batch_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: get\n  operationId: list_batch_jobs_v1_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/{batch_id}/output\n  method: get\n  operationId: download_batch_output_v1_batch__batch_id__output_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch/{batch_id}/errors\n  method: get\n  operationId: download_batch_errors_v1_batch__batch_id__errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /embeddings\n  method: post\n  operationId: createEmbeddings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: chat_completions_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}\n\
  \  method: get\n  operationId: get_model_v1_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: readUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{url}\n  method: get\n  operationId: readUrlByPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rerank\n  method: post\n  operationId: rerank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{q}\n  method: get\n  operationId: search_get_q\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{q}\n  method: post\n  operationId: search_post_q\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search_get_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search_post_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embeddings\n  method: post\n  operationId: embeddings_v1_embeddings_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rerank\n  method: post\n  operationId: rerank_v1_rerank_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/jina-ai/agentic-access/jina-ai-agentic-access.yml
summary_line: 24 operations · 10 acting
tags:
- Artificial Intelligence
- Embeddings
- Machine Learning
- Reranking
- Search
---
