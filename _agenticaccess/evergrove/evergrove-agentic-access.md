---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 17
api_specs:
- filename: evergrove-analysis-api-openapi.yml
  format: yaml
  label: Evergrove Analysis API
  slug: evergrove-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-api-openapi.yml
- filename: evergrove-analysis-result-api-openapi.yml
  format: yaml
  label: Evergrove Analysis Result API
  slug: evergrove-analysis-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-result-api-openapi.yml
- filename: evergrove-annotations-api-openapi.yml
  format: yaml
  label: Evergrove Annotations API
  slug: evergrove-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-api-openapi.yml
- filename: evergrove-annotations-by-analysis-result-id-api-openapi.yml
  format: yaml
  label: Evergrove Annotations By Analysis Result Id API
  slug: evergrove-annotations-by-analysis-result-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-by-analysis-result-id-api-openapi.yml
- filename: evergrove-callback-api-openapi.yml
  format: yaml
  label: Evergrove Callback API
  slug: evergrove-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-callback-api-openapi.yml
- filename: evergrove-error-categories-api-openapi.yml
  format: yaml
  label: Evergrove Error Categories API
  slug: evergrove-error-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-error-categories-api-openapi.yml
- filename: evergrove-health-api-openapi.yml
  format: yaml
  label: Evergrove Health API
  slug: evergrove-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-health-api-openapi.yml
- filename: evergrove-manual-call-batches-api-openapi.yml
  format: yaml
  label: Evergrove Manual Call Batches API
  slug: evergrove-manual-call-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-manual-call-batches-api-openapi.yml
- filename: evergrove-metrics-api-openapi.yml
  format: yaml
  label: Evergrove Metrics API
  slug: evergrove-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-metrics-api-openapi.yml
- filename: evergrove-presigned-download-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Download Url API
  slug: evergrove-presigned-download-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-download-url-api-openapi.yml
- filename: evergrove-presigned-upload-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Upload Url API
  slug: evergrove-presigned-upload-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-upload-url-api-openapi.yml
- filename: evergrove-process-api-openapi.yml
  format: yaml
  label: Evergrove Process API
  slug: evergrove-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-process-api-openapi.yml
- filename: evergrove-recordings-api-openapi.yml
  format: yaml
  label: Evergrove Recordings API
  slug: evergrove-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-recordings-api-openapi.yml
- filename: evergrove-retry-api-openapi.yml
  format: yaml
  label: Evergrove Retry API
  slug: evergrove-retry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-retry-api-openapi.yml
- filename: evergrove-scheduler-api-openapi.yml
  format: yaml
  label: Evergrove Scheduler API
  slug: evergrove-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-scheduler-api-openapi.yml
- filename: evergrove-tasks-api-openapi.yml
  format: yaml
  label: Evergrove Tasks API
  slug: evergrove-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-tasks-api-openapi.yml
- filename: evergrove-transcripts-api-openapi.yml
  format: yaml
  label: Evergrove Transcripts API
  slug: evergrove-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-transcripts-api-openapi.yml
- filename: evergrove-webhooks-api-openapi.yml
  format: yaml
  label: Evergrove Webhooks API
  slug: evergrove-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-webhooks-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 1
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Evergrove Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /scheduler/entities/{entity_id}/can-call
operation_count: 56
overview: 'Evergrove exposes 56 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 38 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Evergrove
provider_slug: evergrove
slug: evergrove-agentic-access
source_filename: evergrove-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/evergrove-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    acting: 39\n    connected: 17\n  by_consequence:\n    write: 38\n    read: 17\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /scheduler/agent-outcomes\n  method: post\n  operationId: report_agent_call_outcome_scheduler_agent_outcomes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/config\n  method: get\n \
  \ operationId: get_scheduler_config_scheduler_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/config\n  method: patch\n  operationId: patch_scheduler_config_scheduler_config_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/requests-by-clinic\n  method: get\n  operationId: get_requests_by_clinic_scheduler_requests_by_clinic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/requests/{scheduled_request_id}\n  method: get\n  operationId: get_scheduled_request_scheduler_requests__scheduled_request_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/requests/{scheduled_request_id}\n  method: delete\n  operationId: delete_scheduled_request_scheduler_requests__scheduled_request_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/requests/{scheduled_request_id}/status\n  method: patch\n  operationId: update_scheduled_request_status_scheduler_requests__scheduled_request_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /scheduler/requests/{scheduled_request_id}/cancel\n  method: post\n  operationId: cancel_scheduled_request_scheduler_requests__scheduled_request_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/requests/{scheduled_request_id}/call-attempts/{call_attempt_id}/generated-outcomes\n  method: patch\n  operationId: update_generated_outcomes_scheduler_requests__scheduled_request_id__call_attempts__call_attempt_id__generated_outcomes_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /scheduler/call-attempts/representative-hangups\n  method: post\n  operationId: mark_representative_hangups_scheduler_call_attempts_representative_hangups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/requests/{scheduled_request_id}/process-transcript\n  method: post\n  operationId: process_transcript_manual_scheduler_requests__scheduled_request_id__process_transcript_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/call-attempts/{call_attempt_id}/reprocess-timed-out-transcript\n\
  \  method: post\n  operationId: reprocess_timed_out_transcript_scheduler_call_attempts__call_attempt_id__reprocess_timed_out_transcript_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/entities\n  method: post\n  operationId: create_or_update_entity_scheduler_entities_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/entities\n  method: get\n  operationId: list_entities_scheduler_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/entities/{entity_id}\n  method: get\n  operationId: get_entity_scheduler_entities__entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/entities/{entity_id}\n  method: patch\n  operationId: update_entity_scheduler_entities__entity_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/entities/{entity_id}/can-call\n  method: patch\n  operationId: override_entity_can_call_scheduler_entities__entity_id__can_call_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /scheduler/call-jobs\n  method: post\n  operationId: post_call_jobs_scheduler_call_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/call-jobs/query\n  method: post\n  operationId: query_call_job_request_snapshots_scheduler_call_jobs_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/entity-batches/{entity_batch_id}/manual-release\n  method: post\n  operationId: manually_release_entity_batch_scheduler_entity_batches__entity_batch_id__manual_release_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/call-jobs/{call_job_id}\n  method: get\n  operationId: get_call_job_scheduler_call_jobs__call_job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduler/call-jobs/{call_job_id}/suspend\n  method: post\n  operationId: suspend_call_job_scheduler_call_jobs__call_job_id__suspend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scheduler/call-jobs/{call_job_id}/recover\n\
  \  method: post\n  operationId: recover_call_job_scheduler_call_jobs__call_job_id__recover_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/livekit\n  method: post\n  operationId: livekit_webhook_webhooks_livekit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/signoz\n  method: post\n  operationId: receive_signoz_webhooks_signoz_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /process\n  method: post\n  operationId: process_recording_process_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /callback/transcription/{object_key}\n  method: put\n  operationId: transcription_callback_callback_transcription__object_key__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/active\n  method: get\n  operationId: get_active_tasks_tasks_active_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /retry\n  method: post\n  operationId: retry_processing_retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /presigned-upload-url\n  method: post\n  operationId: generate_presigned_upload_url_presigned_upload_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /presigned-download-url\n  method: post\n  operationId: generate_presigned_download_url_presigned_download_url_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings\n  method: get\n  operationId: get_recordings_recordings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recordings/{recording_id}/generated-outcomes\n  method: get\n  operationId: get_recording_generated_outcomes_recordings__recording_id__generated_outcomes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recordings/{recording_id}/agent-behavior-evaluation\n  method: get\n  operationId: get_recording_agent_behavior_evaluation_recordings__recording_id__agent_behavior_evaluation_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manual-call-batches\n  method: post\n  operationId: create_manual_call_batch_manual_call_batches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manual-call-batches\n  method: get\n  operationId: list_manual_call_batches_manual_call_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manual-call-batches/{batch_id}/status\n  method: patch\n  operationId: update_manual_call_batch_status_manual_call_batches__batch_id__status_patch\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manual-call-batches/{batch_id}\n  method: delete\n  operationId: delete_manual_call_batch_manual_call_batches__batch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analysis/results/search\n  method: post\n  operationId: post_analysis_results_search_analysis_results_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /metrics/non-concrete-outcomes\n  method: post\n  operationId: post_non_concrete_outcome_counts_metrics_non_concrete_outcomes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics/scheduled-requests\n  method: post\n  operationId: post_scheduled_request_metrics_metrics_scheduled_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analysis-result/{analysis_result_id}\n  method: get\n  operationId: get_analysis_result_analysis_result__analysis_result_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analysis/results/facets\n  method: post\n  operationId: post_analysis_results_facets_analysis_results_facets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /error-categories\n  method: post\n  operationId: create_error_category_error_categories_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /error-categories\n  method: get\n  operationId: get_error_categories_error_categories_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-categories/{category_id}\n  method: put\n  operationId: update_error_category_error_categories__category_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /error-categories/{category_id}\n  method: delete\n  operationId: delete_error_category_error_categories__category_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations/search\n  method:\
  \ post\n  operationId: post_annotations_search_annotations_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations/facets\n  method: post\n  operationId: post_annotations_facets_annotations_facets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations\n  method: post\n  operationId: create_annotation_annotations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations/{annotation_id}\n  method: get\n  operationId: get_annotation_annotations__annotation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /annotations/{annotation_id}\n  method: put\n  operationId: update_annotation_annotations__annotation_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations/{annotation_id}\n  method: delete\n  operationId: delete_annotation_annotations__annotation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /annotations-by-analysis-result-id\n  method: get\n  operationId: get_annotations_by_analysis_result_id_annotations_by_analysis_result_id_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcripts\n  method: delete\n  operationId: delete_transcript_transcripts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/evergrove/agentic-access/evergrove-agentic-access.yml
summary_line: 56 operations · 39 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- Contact Center
- Workers Compensation
- Insurance
- Healthcare
- Voice
- Outbound Calling
- Y Combinator
---
