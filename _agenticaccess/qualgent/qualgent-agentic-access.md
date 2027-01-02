---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 18
api_specs:
- filename: qualgent-apps-api-openapi.yml
  format: yaml
  label: QualGent Apps API
  slug: qualgent-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-apps-api-openapi.yml
- filename: qualgent-bug-reports-api-openapi.yml
  format: yaml
  label: QualGent Bug Reports API
  slug: qualgent-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bug-reports-api-openapi.yml
- filename: qualgent-bugs-api-openapi.yml
  format: yaml
  label: QualGent Bugs API
  slug: qualgent-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bugs-api-openapi.yml
- filename: qualgent-categories-api-openapi.yml
  format: yaml
  label: QualGent Categories API
  slug: qualgent-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-categories-api-openapi.yml
- filename: qualgent-credentials-api-openapi.yml
  format: yaml
  label: QualGent Credentials API
  slug: qualgent-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-credentials-api-openapi.yml
- filename: qualgent-jobs-api-openapi.yml
  format: yaml
  label: QualGent Jobs API
  slug: qualgent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-jobs-api-openapi.yml
- filename: qualgent-missions-api-openapi.yml
  format: yaml
  label: QualGent Missions API
  slug: qualgent-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-missions-api-openapi.yml
- filename: qualgent-system-api-openapi.yml
  format: yaml
  label: QualGent System API
  slug: qualgent-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-system-api-openapi.yml
- filename: qualgent-test-cases-api-openapi.yml
  format: yaml
  label: QualGent Test Cases API
  slug: qualgent-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-cases-api-openapi.yml
- filename: qualgent-test-runs-api-openapi.yml
  format: yaml
  label: QualGent Test Runs API
  slug: qualgent-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-runs-api-openapi.yml
consequence_counts:
  read: 18
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QualGent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'QualGent exposes 33 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QualGent
provider_slug: qualgent
slug: qualgent-agentic-access
source_filename: qualgent-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/qualgent-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 18\n    acting: 15\n  by_consequence:\n    read: 18\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/upload-test-file\n  method: post\n  operationId: upload_test_file_v1_apps_upload_test_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/upload\n  method: post\n  operationId: upload_app_v1_apps_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/list\n  method: get\n  operationId: list_files_v1_apps_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/latest\n  method: get\n  operationId: get_latest_app_v1_apps_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{id}\n  method:\
  \ get\n  operationId: get_app_v1_apps__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/delete\n  method: post\n  operationId: delete_files_v1_apps_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-cases/list\n  method: get\n  operationId: list_test_cases_v1_test_cases_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test-cases\n  method: post\n  operationId: create_test_case_v1_test_cases_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-cases/{test_case_id}\n  method: get\n  operationId: get_test_case_v1_test_cases__test_case_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test-cases/{test_case_id}\n  method: patch\n  operationId: update_test_case_v1_test_cases__test_case_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-cases/{test_case_id}\n  method: delete\n  operationId: delete_test_case_v1_test_cases__test_case_id__delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-cases/run\n  method: post\n  operationId: run_test_v1_test_cases_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/test-cases/run-all\n  method: post\n  operationId: run_all_tests_v1_test_cases_run_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/list\n\
  \  method: get\n  operationId: list_test_run_status_v1_jobs_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/status/{test_run_id}\n  method: get\n  operationId: get_test_run_status_v1_jobs_status__test_run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test-runs/{test_run_id}/steps\n  method: get\n  operationId: get_test_run_steps_v1_test_runs__test_run_id__steps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/test-runs/{test_run_id}/plan\n  method: get\n  operationId: get_test_run_plan_v1_test_runs__test_run_id__plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/missions/submit\n  method: post\n  operationId: submit_missions_v1_missions_submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/missions/submissions\n  method: get\n  operationId: list_submissions_v1_missions_submissions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/missions/submissions/{submission_id}/cancel\n  method: post\n  operationId: cancel_submission_v1_missions_submissions__submission_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/categories/list\n  method: get\n  operationId: list_categories_v1_categories_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/list\n  method: get\n  operationId: list_credentials_v1_credentials_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bugs/list\n  method: get\n  operationId: list_bugs_v1_bugs_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bugs\n  method: get\n  operationId: list_bugs_v1_bugs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/bugs\n  method: post\n  operationId: create_bug_v1_bugs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bugs/{bug_uuid}\n  method: get\n  operationId: get_bug_v1_bugs__bug_uuid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bugs/{bug_uuid}\n  method: patch\n  operationId: update_bug_v1_bugs__bug_uuid__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bugs/{bug_uuid}/runs\n\
  \  method: post\n  operationId: attach_bug_run_v1_bugs__bug_uuid__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bugs/{bug_uuid}/attachment/upload-url\n  method: post\n  operationId: create_attachment_upload_url_v1_bugs__bug_uuid__attachment_upload_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bugs/{bug_uuid}/attachment/finalize\n  method: post\n  operationId: finalize_attachment_v1_bugs__bug_uuid__attachment_finalize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bug-reports\n  method: get\n  operationId: list_bug_reports_v1_bug_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bug-reports/{bug_report_id}\n  method: get\n  operationId: get_bug_report_v1_bug_reports__bug_report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/qualgent/agentic-access/qualgent-agentic-access.yml
summary_line: 33 operations · 15 acting
tags:
- Company
- Mobile Testing
- Test Automation
- Quality Assurance
- Artificial Intelligence
- Computer Vision
- iOS
- Android
- Developer Tools
- MCP
---
