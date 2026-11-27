---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 4
api_specs:
- filename: genomicintelligence-ai-health-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Health API
  slug: genomicintelligence-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-health-api-openapi.yml
- filename: genomicintelligence-ai-tasks-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Tasks API
  slug: genomicintelligence-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-tasks-api-openapi.yml
- filename: genomicintelligence-ai-workflows-api-openapi.yml
  format: yaml
  label: Genomic Intelligence Workflows API
  slug: genomicintelligence-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genomicintelligence-ai/openapi/genomicintelligence-ai-workflows-api-openapi.yml
consequence_counts:
  read: 4
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Genomic Intelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Genomic Intelligence exposes 12 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Genomic Intelligence
provider_slug: genomicintelligence-ai
slug: genomicintelligence-ai-agentic-access
source_filename: genomicintelligence-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/genomicintelligence-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 4\n    acting: 8\n  by_consequence:\n    read: 4\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/jobs/{job_id}\n  method: get\n  operationId: get_job_v1_tasks_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/tasks/jobs\n  method: get\n  operationId: list_jobs_v1_tasks_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/promoter/predict\n  method: post\n  operationId: predict_promoter_v1_tasks_promoter_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/splice/predict\n  method: post\n  operationId: predict_splice_v1_tasks_splice_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/tasks/enhancer/predict\n  method: post\n  operationId: predict_enhancer_v1_tasks_enhancer_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/chromatin/predict\n  method: post\n  operationId: predict_chromatin_v1_tasks_chromatin_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/annotation/predict\n  method: post\n  operationId: predict_annotation_v1_tasks_annotation_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/expression/predict\n  method: post\n  operationId: predict_expression_v1_tasks_expression_predict_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{task}/models\n  method: get\n  operationId: list_task_models_v1_tasks__task__models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflows/find-genes-and-predict-expression\n  method: post\n  operationId: find_genes_and_predict_expression_v1_workflows_find_genes_and_predict_expression_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflows/genomic-variant-interpretation\n  method: post\n  operationId: genomic_variant_interpretation_v1_workflows_genomic_variant_interpretation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/genomicintelligence-ai/agentic-access/genomicintelligence-ai-agentic-access.yml
summary_line: 12 operations · 8 acting
tags:
- Company
- Genomics
- Artificial Intelligence
- Bioinformatics
- DNA
---
