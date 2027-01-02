---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 16
api_specs:
- filename: trainloop-public-api-api-openapi.yml
  format: yaml
  label: TrainLoop Public API
  slug: trainloop-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainloop/openapi/trainloop-public-api-api-openapi.yml
consequence_counts:
  read: 16
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrainLoop Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'TrainLoop exposes 23 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrainLoop
provider_slug: trainloop
slug: trainloop-agentic-access
source_filename: trainloop-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trainloop-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 16\n    acting: 7\n  by_consequence:\n    read: 16\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/pipelines\n  method: get\n  operationId: public_list_pipelines_v1_pipelines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  operationId: public_create_batch_v1_batches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: get\n  operationId: public_list_batches_v1_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{batch_id}\n  method: get\n  operationId: public_get_batch_v1_batches__batch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{batch_id}/items\n  method: get\n  operationId: public_list_batch_items_v1_batches__batch_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{batch_id}/cancel\n  method: post\n  operationId: public_cancel_batch_v1_batches__batch_id__cancel_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: public_list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}/scaling/schedules\n  method: get\n  operationId: public_get_model_schedules_v1_models__model_id__scaling_schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/spend\n  method: get\n  operationId: public_get_billing_spend_v1_billing_spend_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/spend/tenants\n  method: get\n  operationId: public_get_billing_spend_by_tenant_v1_billing_spend_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/review/queue\n  method: get\n  operationId: public_get_review_queue_v1_review_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/review\n  method: post\n  operationId: public_submit_review_v1_review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/traces\n  method: get\n  operationId: public_list_traces_v1_traces_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/summary\n  method: get\n  operationId: public_get_trace_summary_v1_traces_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/{trace_key}\n  method: get\n  operationId: public_get_trace_v1_traces__trace_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/training-runs/{run_id}/rollout-files\n  method: get\n  operationId: public_list_rollout_files_v1_training_runs__run_id__rollout_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/training-runs/{run_id}/rollout-files/{filename}\n\
  \  method: get\n  operationId: public_get_rollout_file_v1_training_runs__run_id__rollout_files__filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eval-groups\n  method: get\n  operationId: public_list_eval_groups_v1_eval_groups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eval-groups\n  method: post\n  operationId: public_upsert_eval_group_v1_eval_groups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/eval-groups/{slug}/export\n  method: get\n  operationId: public_export_eval_group_v1_eval_groups__slug__export_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eval-groups/{slug}/splits\n  method: put\n  operationId: public_set_eval_task_splits_v1_eval_groups__slug__splits_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evals\n  method: post\n  operationId: public_upsert_eval_task_v1_evals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evals/{slug}/runs\n  method: post\n  operationId: public_create_eval_run_v1_evals__slug__runs_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trainloop/agentic-access/trainloop-agentic-access.yml
summary_line: 23 operations · 7 acting
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Model Training
- Evaluation
- Reinforcement Learning
- MCP
---
