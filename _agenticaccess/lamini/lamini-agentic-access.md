---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 14
api_specs:
- filename: lamini-embeddings-api-openapi.yml
  format: yaml
  label: Lamini Embeddings API
  slug: lamini-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-embeddings-api-openapi.yml
- filename: lamini-classifier-api-openapi.yml
  format: yaml
  label: Lamini Classifier API
  slug: lamini-classifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-classifier-api-openapi.yml
- filename: lamini-completions-api-openapi.yml
  format: yaml
  label: Lamini Completions API
  slug: lamini-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-completions-api-openapi.yml
- filename: lamini-memory-rag-api-openapi.yml
  format: yaml
  label: Lamini memory rag API
  slug: lamini-memory-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-memory-rag-api-openapi.yml
- filename: lamini-model-management-api-openapi.yml
  format: yaml
  label: Lamini model management API
  slug: lamini-model-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-model-management-api-openapi.yml
- filename: lamini-train-api-openapi.yml
  format: yaml
  label: Lamini Train API
  slug: lamini-train-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamini/openapi/lamini-train-api-openapi.yml
consequence_counts:
  read: 14
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lamini Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'Lamini exposes 32 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lamini
provider_slug: lamini
slug: lamini-agentic-access
source_filename: lamini-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lamini-classifier-api-openapi.yml, openapi/lamini-completions-api-openapi.yml,\n  openapi/lamini-embeddings-api-openapi.yml, openapi/lamini-memory-rag-api-openapi.yml, openapi/lamini-model-management-api-openapi.yml,\n  openapi/lamini-train-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 18\n    connected: 14\n  by_consequence:\n    write: 18\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/classifier/initialize\n  method: post\n  operationId: initialize_v2_classifier_initialize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/add\n  method: post\n  operationId: add_v2_classifier_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/train\n  method: post\n  operationId: train_v2_classifier_train_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/register\n  method: post\n  operationId: register_v2_classifier_register_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/update_job\n  method: post\n  operationId: update_job_v2_classifier_update_job_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/{job_id}/status\n  method: get\n  operationId: status_v2_classifier__job_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/classifier/{model_id}/classify\n  method: post\n  operationId: classify_v2_classifier__model_id__classify_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/{project_name}/models\n  method: get\n  operationId: list_models_with_metadata_for_project_v2_classifier__project_name__models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/classifier/{project_name}/datasets\n  method: get\n  operationId: list_datasets_for_project_v2_classifier__project_name__datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/classifier/{project_name}/{dataset_name}/download\n  method: get\n  operationId: download_dataset_for_project_v2_classifier__project_name___dataset_name__download_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/classifier/{project_name}/{dataset_name}\n  method: delete\n  operationId: delete_datasets_for_project_v2_classifier__project_name___dataset_name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/classifier/projects\n  method: get\n  operationId: list_projects_for_user_v2_classifier_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/classifier/{project_name}/jobs\n  method: get\n  operationId: list_jobs_for_project_v2_classifier__project_name__jobs_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch_completions\n  method: post\n  operationId: batch_completion_v1_batch_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch_completions/{id}/result\n  method: get\n  operationId: batch_completion_result_v1_batch_completions__id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/completions\n  method: post\n  operationId: completions_v2_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/streaming_completions\n  method: post\n  operationId: streaming_completions_v3_streaming_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/streaming_completions/{id}/result\n  method: get\n  operationId: streaming_completion_result_v3_streaming_completions__id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/embedding\n  method: post\n  operationId: embedding_v1_embedding_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alpha/memory-rag/add-index\n  method: post\n  operationId: memory_rag_add_index_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alpha/memory-rag/completions\n  method: post\n  operationId: memory_rag_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /alpha/memory-rag/status\n  method: get\n  operationId: memory_rag_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /alpha/memory-rag/suggestions\n  method: post\n  operationId: memory_rag_suggestions_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /alpha/memory-rag/train\n  method: post\n  operationId: memory_rag_train_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1alpha/downloaded_models/\n  method: get\n  operationId: all_models_v1alpha_downloaded_models__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1alpha/downloaded_models/\n  method: post\n  operationId: start_download_models_v1alpha_downloaded_models__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1alpha/downloaded_models\n  method: get\n  operationId: all_models_v1alpha_downloaded_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1alpha/downloaded_models\n  method: post\n  operationId: start_download_models_v1alpha_downloaded_models_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/train\n  method: post\n  operationId: train_v1_train_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/train/jobs/{job_id}\n  method: get\n  operationId: train_status_v1_train_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/train/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_training_job_v1_train_jobs__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/train/jobs/{job_id}/resume\n  method: post\n  operationId:\
  \ resume_training_job_v1_train_jobs__job_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lamini/agentic-access/lamini-agentic-access.yml
summary_line: 32 operations · 18 acting
tags:
- Artificial Intelligence
- LLM
- Fine-Tuning
- Memory Tuning
- Inference
---
