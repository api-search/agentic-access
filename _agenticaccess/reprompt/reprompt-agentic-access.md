---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 11
api_specs:
- filename: reprompt-attributes-api-openapi.yml
  format: yaml
  label: Reprompt Attributes API
  slug: reprompt-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-attributes-api-openapi.yml
- filename: reprompt-batches-api-openapi.yml
  format: yaml
  label: Reprompt Batches API
  slug: reprompt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-batches-api-openapi.yml
- filename: reprompt-enrichments-api-openapi.yml
  format: yaml
  label: Reprompt Enrichments API
  slug: reprompt-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-enrichments-api-openapi.yml
- filename: reprompt-exports-api-openapi.yml
  format: yaml
  label: Reprompt Exports API
  slug: reprompt-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-exports-api-openapi.yml
- filename: reprompt-jobs-api-openapi.yml
  format: yaml
  label: Reprompt Jobs API
  slug: reprompt-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-jobs-api-openapi.yml
- filename: reprompt-place-enrichment-api-openapi.yml
  format: yaml
  label: Reprompt Place Enrichment API
  slug: reprompt-place-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-place-enrichment-api-openapi.yml
- filename: reprompt-search-answers-api-openapi.yml
  format: yaml
  label: Reprompt Search & Answers API
  slug: reprompt-search-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reprompt/openapi/reprompt-search-answers-api-openapi.yml
consequence_counts:
  read: 11
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Reprompt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Reprompt exposes 21 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reprompt
provider_slug: reprompt
slug: reprompt-agentic-access
source_filename: reprompt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/reprompt-enrichment-v2-openapi.yml, openapi/reprompt-place-enrichment-openapi.yml,\n  openapi/reprompt-search-ask-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 10\n    connected: 11\n  by_consequence:\n    write: 10\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /enrich\n  method: post\n  operationId: enrich_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attributes\n\
  \  method: get\n  operationId: list_attributes_attributes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/enrich\n  method: post\n  operationId: submit_enrichment__org_slug__place_enrichment_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/jobs\n  method: post\n  operationId: submit_job__org_slug__place_enrichment_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /place_enrichment/jobs\n  method: get\n  operationId: retrieve_jobs_endpoint__org_slug__place_enrichment_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/jobs/{place_id}\n  method: get\n  operationId: get_job_by_id__org_slug__place_enrichment_jobs__place_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/jobs/{place_id}\n  method: delete\n  operationId: delete_job_endpoint__org_slug__place_enrichment_jobs__place_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/jobs/reprocess\n\
  \  method: post\n  operationId: reprocess_jobs__org_slug__place_enrichment_jobs_reprocess_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/batches\n  method: post\n  operationId: submit_batch__org_slug__place_enrichment_batches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/batches\n  method: get\n  operationId: list_all_batches_endpoint__org_slug__place_enrichment_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/batches/{batch_id}\n  method: get\n  operationId: get_batch_status_endpoint__org_slug__place_enrichment_batches__batch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/batches/{batch_id}\n  method: delete\n  operationId: delete_batch_endpoint__org_slug__place_enrichment_batches__batch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/batches/{batch_id}\n  method: put\n  operationId: update_batch_endpoint__org_slug__place_enrichment_batches__batch_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/batches/{batch_id}/reprocess\n  method: post\n  operationId: reprocess_batch_endpoint__org_slug__place_enrichment_batches__batch_id__reprocess_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/exports\n  method: post\n  operationId: create_place_enrichment_export__org_slug__place_enrichment_exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /place_enrichment/exports\n  method: get\n  operationId: list_place_enrichment_exports__org_slug__place_enrichment_exports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/exports/{export_id}\n  method: get\n  operationId: get_place_enrichment_export__org_slug__place_enrichment_exports__export_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/exports/{export_id}/download\n  method: get\n  operationId: download_place_enrichment_export__org_slug__place_enrichment_exports__export_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /place_enrichment/attributes\n\
  \  method: get\n  operationId: get_enrichment_attributes__org_slug__place_enrichment_attributes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reprompt/agentic-access/reprompt-agentic-access.yml
summary_line: 21 operations · 10 acting
tags:
- Company
- Place Data
- Data Enrichment
- Business Data
- Location Data
- KYB
- Web Search
- AI Agents
- Geospatial
---
