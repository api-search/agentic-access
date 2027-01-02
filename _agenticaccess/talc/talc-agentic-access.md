---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: talc-dataset-api-openapi.yml
  format: yaml
  label: Talc Dataset API
  slug: talc-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-dataset-api-openapi.yml
- filename: talc-evals-api-openapi.yml
  format: yaml
  label: Talc Evals API
  slug: talc-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-evals-api-openapi.yml
- filename: talc-kb-api-openapi.yml
  format: yaml
  label: Talc Kb API
  slug: talc-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talc/openapi/talc-kb-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Talc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Talc exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Talc
provider_slug: talc
slug: talc-agentic-access
source_filename: talc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/talc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /kb/list\n  method: get\n  operationId: list_knowledge_bases_kb_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evals/kb/list\n  method: get\n  operationId: list_knowledge_bases_evals_kb_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/generate/{job_id}\n\
  \  method: get\n  operationId: get_dataset_creation_job_dataset_generate__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evals/dataset/generate/{job_id}\n  method: get\n  operationId: get_dataset_creation_job_evals_dataset_generate__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/jobstatus/{dataset_id}/\n  method: get\n  operationId: get_job_by_dataset_dataset_jobstatus__dataset_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/recent\n  method: get\n  operationId: get_recent_datasets_dataset_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /dataset/generate/\n  method: post\n  operationId: generate_dataset_dataset_generate__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evals/dataset/generate/\n  method: post\n  operationId: generate_dataset_evals_dataset_generate__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dataset/{dataset_id}\n  method: get\n  operationId: get_dataset_dataset__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /evals/dataset/{dataset_id}\n  method: get\n  operationId: get_dataset_evals_dataset__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kb/create/{friendly_name}\n  method: post\n  operationId: upload_kb_kb_create__friendly_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evals/kb/create/{friendly_name}\n  method: post\n  operationId: upload_kb_evals_kb_create__friendly_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/talc/agentic-access/talc-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Healthcare
- Medical Records
- LLM Evaluation
- Synthetic Data
- Data Extraction
---
