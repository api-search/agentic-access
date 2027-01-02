---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 13
api_specs:
- filename: future-family-download-batch-job-report-api-openapi.yml
  format: yaml
  label: Future Family Download Batch Job Report API
  slug: future-family-download-batch-job-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-download-batch-job-report-api-openapi.yml
- filename: future-family-download-contract-error-file-api-openapi.yml
  format: yaml
  label: Future Family Download Contract Error File API
  slug: future-family-download-contract-error-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-download-contract-error-file-api-openapi.yml
- filename: future-family-download-contract-report-api-openapi.yml
  format: yaml
  label: Future Family Download Contract Report API
  slug: future-family-download-contract-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-download-contract-report-api-openapi.yml
- filename: future-family-download-error-file-api-openapi.yml
  format: yaml
  label: Future Family Download Error File API
  slug: future-family-download-error-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-download-error-file-api-openapi.yml
- filename: future-family-download-job-run-history-api-openapi.yml
  format: yaml
  label: Future Family Download Job Run History API
  slug: future-family-download-job-run-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-download-job-run-history-api-openapi.yml
- filename: future-family-file-processing-api-openapi.yml
  format: yaml
  label: Future Family File Processing API
  slug: future-family-file-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-file-processing-api-openapi.yml
- filename: future-family-get-batch-job-history-api-openapi.yml
  format: yaml
  label: Future Family Get Batch Job History API
  slug: future-family-get-batch-job-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-get-batch-job-history-api-openapi.yml
- filename: future-family-get-batch-jobs-api-openapi.yml
  format: yaml
  label: Future Family Get Batch Jobs API
  slug: future-family-get-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-get-batch-jobs-api-openapi.yml
- filename: future-family-healthz-api-openapi.yml
  format: yaml
  label: Future Family Healthz API
  slug: future-family-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-healthz-api-openapi.yml
- filename: future-family-sales-summary-api-openapi.yml
  format: yaml
  label: Future Family Sales Summary API
  slug: future-family-sales-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/future-family/openapi/future-family-sales-summary-api-openapi.yml
consequence_counts:
  read: 13
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Future Family Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Future Family exposes 15 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Future Family
provider_slug: future-family
slug: future-family-agentic-access
source_filename: future-family-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/future-family-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 13\n    acting: 2\n  by_consequence:\n    read: 13\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /buyers\n  method: get\n  operationId: get_buyers_buyers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buyers/{buyer_id}/eligible-loans\n  method: get\n  operationId: get_eligible_loans_buyers__buyer_id__eligible_loans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /buyers/{buyer_id}/download\n  method: post\n  operationId: download_selected_loans_buyers__buyer_id__download_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buyers/{buyer_id}/calculate\n  method: post\n  operationId: calculate_criteria_buyers__buyer_id__calculate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculations/{calculation_run_id}/stream\n  method: get\n  operationId: stream_calculation_results_calculations__calculation_run_id__stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /calculations/{calculation_run_id}/cut-report\n  method: post\n  operationId: cut_report_calculations__calculation_run_id__cut_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /file-processing\n  method: get\n  operationId: get_file_processing_data_file_processing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_batch_jobs\n  method: get\n  operationId: get_batch_jobs_get_batch_jobs_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_batch_job_history/{job_id}\n  method: get\n  operationId: get_batch_job_history_get_batch_job_history__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-error-file/{file_id}\n  method: get\n  operationId: download_error_file_download_error_file__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-batch-job-report/{job_id}\n  method: get\n  operationId: download_batch_job_report_download_batch_job_report__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-job-run-history/{run_id}\n  method: get\n\
  \  operationId: download_job_run_history_download_job_run_history__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-contract-report/{run_id}\n  method: get\n  operationId: download_contract_report_download_contract_report__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download-contract-error-file/{run_id}\n  method: get\n  operationId: download_contract_error_file_download_contract_error_file__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/future-family/agentic-access/future-family-agentic-access.yml
summary_line: 15 operations · 2 acting
tags:
- Fertility Financing
- IVF Loans
- Clinic Matching
- Patient Support
- Medication Discounts
- Reimbursement Insurance
---
