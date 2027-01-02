---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 40
api_specs:
- filename: onfido-addresses-api-openapi.yml
  format: yaml
  label: Onfido Addresses API
  slug: onfido-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-addresses-api-openapi.yml
- filename: onfido-applicants-api-openapi.yml
  format: yaml
  label: Onfido Applicants API
  slug: onfido-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-applicants-api-openapi.yml
- filename: onfido-checks-api-openapi.yml
  format: yaml
  label: Onfido Checks API
  slug: onfido-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-checks-api-openapi.yml
- filename: onfido-documents-api-openapi.yml
  format: yaml
  label: Onfido Documents API
  slug: onfido-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-documents-api-openapi.yml
- filename: onfido-electronic-api-openapi.yml
  format: yaml
  label: Onfido Electronic API
  slug: onfido-electronic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-electronic-api-openapi.yml
- filename: onfido-extractions-api-openapi.yml
  format: yaml
  label: Onfido Extractions API
  slug: onfido-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-extractions-api-openapi.yml
- filename: onfido-live-api-openapi.yml
  format: yaml
  label: Onfido Live API
  slug: onfido-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-live-api-openapi.yml
- filename: onfido-motion-api-openapi.yml
  format: yaml
  label: Onfido Motion API
  slug: onfido-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-motion-api-openapi.yml
- filename: onfido-photos-api-openapi.yml
  format: yaml
  label: Onfido Photos API
  slug: onfido-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-photos-api-openapi.yml
- filename: onfido-pings-api-openapi.yml
  format: yaml
  label: Onfido Pings API
  slug: onfido-pings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-pings-api-openapi.yml
- filename: onfido-repeat-api-openapi.yml
  format: yaml
  label: Onfido Repeat API
  slug: onfido-repeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-repeat-api-openapi.yml
- filename: onfido-reports-api-openapi.yml
  format: yaml
  label: Onfido Reports API
  slug: onfido-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-reports-api-openapi.yml
- filename: onfido-results-api-openapi.yml
  format: yaml
  label: Onfido Results API
  slug: onfido-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-results-api-openapi.yml
- filename: onfido-token-api-openapi.yml
  format: yaml
  label: Onfido Token API
  slug: onfido-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-token-api-openapi.yml
- filename: onfido-watchlist-api-openapi.yml
  format: yaml
  label: Onfido Watchlist API
  slug: onfido-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-watchlist-api-openapi.yml
- filename: onfido-webhooks-api-openapi.yml
  format: yaml
  label: Onfido Webhooks API
  slug: onfido-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-webhooks-api-openapi.yml
- filename: onfido-workflows-api-openapi.yml
  format: yaml
  label: Onfido Workflows API
  slug: onfido-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-workflows-api-openapi.yml
consequence_counts:
  read: 40
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Onfido Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 65
overview: 'Onfido exposes 65 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read and 25 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Onfido
provider_slug: onfido
slug: onfido-agentic-access
source_filename: onfido-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/onfido-addresses-api-openapi.yml, openapi/onfido-applicants-api-openapi.yml,\n  openapi/onfido-checks-api-openapi.yml, openapi/onfido-documents-api-openapi.yml, openapi/onfido-electronic-api-openapi.yml,\n  openapi/onfido-extractions-api-openapi.yml, openapi/onfido-live-api-openapi.yml, openapi/onfido-motion-api-openapi.yml,\n  openapi/onfido-photos-api-openapi.yml, openapi/onfido-pings-api-openapi.yml, openapi/onfido-repeat-api-openapi.yml,\n  openapi/onfido-reports-api-openapi.yml, openapi/onfido-results-api-openapi.yml, openapi/onfido-token-api-openapi.yml,\n  openapi/onfido-watchlist-api-openapi.yml, openapi/onfido-webhooks-api-openapi.yml, openapi/onfido-workflows-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 65\n  by_action_class:\n    connected: 40\n    acting: 25\n  by_consequence:\n    read: 40\n    write: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /addresses/pick\n  method: get\n  operationId: find_addresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applicants\n  method: get\n  operationId: list_applicants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applicants\n  method: post\n  operationId: create_applicant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applicants/{applicant_id}\n  method:\
  \ delete\n  operationId: delete_applicant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applicants/{applicant_id}\n  method: get\n  operationId: find_applicant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applicants/{applicant_id}\n  method: put\n  operationId: update_applicant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applicants/{applicant_id}/restore\n  method: post\n  operationId: restore_applicant\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks\n  method: get\n  operationId: list_checks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checks\n  method: post\n  operationId: create_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}\n  method: get\n  operationId: find_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /checks/{check_id}/resume\n  method: post\n  operationId: resume_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checks/{check_id}/download\n  method: get\n  operationId: download_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: get\n  operationId: list_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: post\n  operationId: upload_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{document_id}\n  method: get\n  operationId: find_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}/download\n  method: get\n  operationId: download_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{document_id}/video/download\n  method: get\n  operationId: download_document_video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qualified_electronic_signature/documents\n  method: get\n  operationId: download_qes_document\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions\n  method: post\n  operationId: extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live_photos\n  method: get\n  operationId: list_live_photos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_photos\n  method: post\n  operationId: upload_live_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /live_photos/{live_photo_id}\n  method: get\n  operationId: find_live_photo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_photos/{live_photo_id}/download\n  method: get\n  operationId: download_live_photo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_videos\n  method: get\n  operationId: list_live_videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_videos/{live_video_id}\n  method: get\n  operationId: find_live_video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_videos/{live_video_id}/download\n\
  \  method: get\n  operationId: download_live_video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_videos/{live_video_id}/frame\n  method: get\n  operationId: download_live_video_frame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /motion_captures\n  method: get\n  operationId: list_motion_captures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /motion_captures/{motion_capture_id}\n  method: get\n  operationId: find_motion_capture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /motion_captures/{motion_capture_id}/download\n  method: get\n  operationId: download_motion_capture\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /motion_captures/{motion_capture_id}/frame\n  method: get\n  operationId: download_motion_capture_frame\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /id_photos\n  method: get\n  operationId: list_id_photos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /id_photos\n  method: post\n  operationId: upload_id_photo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /id_photos/{id_photo_id}\n  method:\
  \ get\n  operationId: find_id_photo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /id_photos/{id_photo_id}/download\n  method: get\n  operationId: download_id_photo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repeat_attempts/{report_id}\n  method: get\n  operationId: list_repeat_attempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  operationId: list_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{report_id}\n  method: get\n  operationId: find_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{report_id}/resume\n  method: post\n  operationId: resume_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/{report_id}/cancel\n  method: post\n  operationId: cancel_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /results_feedback\n  method: post\n  operationId: post_results_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk_token\n  method: post\n  operationId: generate_sdk_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist_monitors\n  method: get\n  operationId: list_watchlist_monitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist_monitors\n  method: post\n  operationId: create_watchlist_monitor\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist_monitors/{monitor_id}\n  method: delete\n  operationId: delete_watchlist_monitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist_monitors/{monitor_id}\n  method: get\n  operationId: find_watchlist_monitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist_monitors/{monitor_id}/matches\n  method: get\n  operationId: list_watchlist_monitor_matches\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist_monitors/{monitor_id}/matches\n  method: patch\n  operationId: update_watchlist_monitor_match\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist_monitors/{monitor_id}/new_report\n  method: post\n  operationId: force_report_creation_from_watchlist_monitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: list_webhooks\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhook_id}\n  method: get\n  operationId: find_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhook_id}\n  method: put\n  operationId: update_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/resend\n  method: post\n  operationId: resend_webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs\n  method: get\n  operationId: list_workflow_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /workflow_runs\n  method: post\n  operationId: create_workflow_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs/{workflow_run_id}\n  method: get\n  operationId: find_workflow_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow_runs/{workflow_run_id}/signed_evidence_file\n  method: get\n  operationId: download_signed_evidence_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow_runs/{workflow_run_id}/tasks\n  method: get\n  operationId: list_tasks\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow_runs/{workflow_run_id}/tasks/{task_id}\n  method: get\n  operationId: find_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflow_runs/{workflow_run_id}/tasks/{task_id}/complete\n  method: post\n  operationId: complete_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs/{workflow_run_id}/timeline_file\n  method: post\n  operationId: create_timeline_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflow_runs/{workflow_run_id}/timeline_file/{timeline_file_id}\n  method: get\n  operationId: find_timeline_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/onfido/agentic-access/onfido-agentic-access.yml
summary_line: 65 operations · 25 acting
tags:
- Authentication
- Identity
- Verification
- Identity Verification
- KYC
- Document Verification
- Biometrics
---
