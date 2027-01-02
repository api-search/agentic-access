---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 13
api_specs:
- filename: scanforai-com-classes-api-openapi.yml
  format: yaml
  label: ScanForAI Classes API
  slug: scanforai-com-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-api-openapi.yml
- filename: scanforai-com-classes-public-api-openapi.yml
  format: yaml
  label: ScanForAI Classes Public API
  slug: scanforai-com-classes-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-public-api-openapi.yml
- filename: scanforai-com-cleanup-api-openapi.yml
  format: yaml
  label: ScanForAI Cleanup API
  slug: scanforai-com-cleanup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-cleanup-api-openapi.yml
- filename: scanforai-com-feedback-api-openapi.yml
  format: yaml
  label: ScanForAI Feedback API
  slug: scanforai-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-feedback-api-openapi.yml
- filename: scanforai-com-health-api-openapi.yml
  format: yaml
  label: ScanForAI Health API
  slug: scanforai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-health-api-openapi.yml
- filename: scanforai-com-injection-api-openapi.yml
  format: yaml
  label: ScanForAI Injection API
  slug: scanforai-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-injection-api-openapi.yml
- filename: scanforai-com-ratings-api-openapi.yml
  format: yaml
  label: ScanForAI Ratings API
  slug: scanforai-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-ratings-api-openapi.yml
- filename: scanforai-com-report-api-openapi.yml
  format: yaml
  label: ScanForAI Report API
  slug: scanforai-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-report-api-openapi.yml
- filename: scanforai-com-scan-api-openapi.yml
  format: yaml
  label: ScanForAI Scan API
  slug: scanforai-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-scan-api-openapi.yml
consequence_counts:
  read: 13
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScanForAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'ScanForAI exposes 33 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 20 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScanForAI
provider_slug: scanforai-com
slug: scanforai-com-agentic-access
source_filename: scanforai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/scanforai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 20\n    connected: 13\n  by_consequence:\n    write: 20\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/scan\n  method: post\n  operationId: scan_endpoint_api_scan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extract\n  method: post\n  operationId: extract_endpoint_api_extract_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/fetch-url\n  method: post\n  operationId: fetch_url_endpoint_api_fetch_url_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verify\n  method: post\n  operationId: verify_endpoint_api_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/config\n  method: get\n  operationId: config_api_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scan/image\n  method: post\n  operationId: scan_image_api_scan_image_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cleanup\n  method: post\n  operationId: cleanup_api_cleanup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cleanup\n  method: get\n  operationId: list_items_api_cleanup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/cleanup\n  method: delete\n  operationId: delete_all_api_cleanup_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cleanup/file\n  method: post\n  operationId: cleanup_file_api_cleanup_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cleanup/{hid}\n  method: get\n  operationId: get_item_api_cleanup__hid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/cleanup/{hid}\n  method: delete\n  operationId: delete_item_api_cleanup__hid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report\n  method: post\n  operationId: report_api_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/report/injection\n  method: post\n  operationId: injection_report_api_report_injection_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: give_feedback_api_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ratings\n  method: post\n  operationId: rate_api_ratings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ratings/summary\n  method: get\n  operationId: summary_api_ratings_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/injection/image\n  method: post\n  operationId: scan_image_api_injection_image_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/injection/quota\n  method: get\n  operationId: quota_api_injection_quota_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes\n  method: get\n  operationId: list_classes_api_classes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes\n  method: post\n  operationId: create_class_api_classes_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/classes/{class_id}\n  method: patch\n  operationId: edit_class_api_classes__class_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/classes/{class_id}\n  method: delete\n  operationId: delete_class_api_classes__class_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/classes/{class_id}/submissions\n  method: get\n  operationId: submissions_api_classes__class_id__submissions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes/{class_id}/close\n  method: post\n  operationId: close_class_api_classes__class_id__close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/classes/{class_id}/rotate\n  method: post\n  operationId: rotate_code_api_classes__class_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/classes/{class_id}/submissions/{sid}\n  method: delete\n  operationId: delete_submission_api_classes__class_id__submissions__sid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/classes/{class_id}/submissions/{sid}/report.pdf\n  method: get\n  operationId: submission_report_api_classes__class_id__submissions__sid__report_pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/classes/{class_id}/export.csv\n  method: get\n  operationId: export_csv_api_classes__class_id__export_csv_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/c/{code}\n  method: get\n  operationId: class_info_api_c__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/c/{code}/qr.png\n  method: get\n  operationId: class_qr_api_c__code__qr_png_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/c/{code}/submit\n  method: post\n  operationId: submit_api_c__code__submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scanforai-com/agentic-access/scanforai-com-agentic-access.yml
summary_line: 33 operations · 20 acting
tags:
- AI Detection
- Text Analysis
- Privacy-Focused
- Multi-language
---
