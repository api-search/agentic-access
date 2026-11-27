---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 16
api_specs:
- filename: misata-studio-datasets-api-openapi.yml
  format: yaml
  label: Misata Datasets API
  slug: misata-studio-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misata-studio/openapi/misata-studio-datasets-api-openapi.yml
consequence_counts:
  read: 16
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Misata Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Misata exposes 24 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Misata
provider_slug: misata-studio
slug: misata-studio-agentic-access
source_filename: misata-studio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/misata-studio-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 8\n    connected: 16\n  by_consequence:\n    write: 8\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/datasets\n  method: post\n  operationId: create_dataset_v1_datasets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n  method: get\n  operationId: list_datasets_v1_datasets_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}\n  method: get\n  operationId: get_dataset_v1_datasets__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}\n  method: delete\n  operationId: delete_dataset_v1_datasets__dataset_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{dataset_id}/events\n  method: get\n  operationId: dataset_events_v1_datasets__dataset_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/cancel\n  method: post\n  operationId: cancel_dataset_v1_datasets__dataset_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{dataset_id}/tables\n  method: get\n  operationId: list_tables_v1_datasets__dataset_id__tables_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/tables/{table}\n  method: get\n  operationId: get_table_v1_datasets__dataset_id__tables__table__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/exports\n\
  \  method: post\n  operationId: create_export_v1_datasets__dataset_id__exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{dataset_id}/load\n  method: post\n  operationId: load_dataset_v1_datasets__dataset_id__load_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{dataset_id}/query\n  method: post\n  operationId: query_dataset_v1_datasets__dataset_id__query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/answer-key\n  method: get\n  operationId: answer_key_v1_datasets__dataset_id__answer_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/questions\n  method: get\n  operationId: questions_v1_datasets__dataset_id__questions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/check\n  method: post\n  operationId: check_v1_datasets__dataset_id__check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-secret\n  method:\
  \ get\n  operationId: webhook_secret_v1_webhook_secret_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instructions\n  method: get\n  operationId: get_instructions_v1_instructions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instructions\n  method: put\n  operationId: put_instructions_v1_instructions_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/datasets/{dataset_id}/revisions\n  method: post\n  operationId: create_revision_v1_datasets__dataset_id__revisions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/{dataset_id}/revisions\n  method: get\n  operationId: list_revisions_v1_datasets__dataset_id__revisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/revisions/{revision_id}\n  method: get\n  operationId: get_revision_v1_datasets__dataset_id__revisions__revision_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/datasets/{dataset_id}/versions\n  method: get\n  operationId: versions_v1_datasets__dataset_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/controls\n  method: get\n  operationId: controls_v1_datasets__dataset_id__controls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset_id}/story\n  method: get\n  operationId: story_v1_datasets__dataset_id__story_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/misata-studio/agentic-access/misata-studio-agentic-access.yml
summary_line: 24 operations · 8 acting
tags:
- Synthetic Data
- Artificial Intelligence
- Analytics
- Datasets
- Software-as-a-Service
---
