---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 3
api_specs:
- filename: rippit-com-bulk-api-openapi.yml
  format: yaml
  label: Rippit Bulk API
  slug: rippit-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-api-openapi.yml
- filename: rippit-com-bulk-export-api-openapi.yml
  format: yaml
  label: Rippit Bulk Export API
  slug: rippit-com-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-export-api-openapi.yml
- filename: rippit-com-bulk-ingest-api-openapi.yml
  format: yaml
  label: Rippit Bulk Ingest API
  slug: rippit-com-bulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-ingest-api-openapi.yml
consequence_counts:
  read: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rippit Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Rippit exposes 12 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rippit
provider_slug: rippit-com
slug: rippit-com-agentic-access
source_filename: rippit-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rippit-com-bulk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 9\n    connected: 3\n  by_consequence:\n    write: 9\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /bulk_ingest/jobs/{job_id}/start\n  method: post\n  operationId: post_job_start_bulk_ingest_jobs__job_id__start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/conversation_sources\n  method: get\n  operationId:\
  \ get_conversation_sources_bulk_ingest_conversation_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk_ingest/conversation_sources\n  method: post\n  operationId: post_conversation_source_bulk_ingest_conversation_sources_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/conversation_blocks/bulk\n  method: post\n  operationId: post_conversation_blocks_bulk_bulk_ingest_conversation_blocks_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/datasets\n  method: post\n  operationId: post_dataset_bulk_ingest_datasets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/datasets\n  method: get\n  operationId: get_datasets_bulk_ingest_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk_ingest/datasets\n  method: patch\n  operationId: patch_dataset_by_query_bulk_ingest_datasets_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/datasets/{dataset_id}\n  method: patch\n  operationId: patch_dataset_bulk_ingest_datasets__dataset_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/datasets/bulk\n  method: post\n  operationId: post_dataset_bulk_by_query_bulk_ingest_datasets_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_ingest/datasets/{dataset_id}/bulk\n  method: post\n  operationId: post_dataset_bulk_bulk_ingest_datasets__dataset_id__bulk_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk_export/tables\n  method: post\n  operationId: create_export_job_bulk_export_tables_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/jobs/{job_id}\n  method: get\n  operationId: get_job_bulk_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rippit-com/agentic-access/rippit-com-agentic-access.yml
summary_line: 12 operations · 9 acting
tags:
- Company
- Data Platform
- Artificial Intelligence
- Growth Data
- Integration
- Analytics
---
