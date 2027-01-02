---
acting_count: 85
action_class_counts:
  acting: 85
  connected: 113
api_specs:
- filename: phenomix-sciences-account-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Account APIs API
  slug: phenomix-sciences-account-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-account-apis-api-openapi.yml
- filename: phenomix-sciences-admin-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Admin APIs API
  slug: phenomix-sciences-admin-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-admin-apis-api-openapi.yml
- filename: phenomix-sciences-app-config-api-openapi.yml
  format: yaml
  label: Phenomix Sciences App Config API
  slug: phenomix-sciences-app-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-app-config-api-openapi.yml
- filename: phenomix-sciences-auth-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Auth apis API
  slug: phenomix-sciences-auth-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-auth-apis-api-openapi.yml
- filename: phenomix-sciences-check-sample-id-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Check Sample ID API
  slug: phenomix-sciences-check-sample-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-check-sample-id-api-openapi.yml
- filename: phenomix-sciences-external-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences External apis API
  slug: phenomix-sciences-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-external-apis-api-openapi.yml
- filename: phenomix-sciences-health-check-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Health check API
  slug: phenomix-sciences-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-health-check-api-openapi.yml
- filename: phenomix-sciences-kpi-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences KPI apis API
  slug: phenomix-sciences-kpi-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-kpi-apis-api-openapi.yml
- filename: phenomix-sciences-patient-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Patient APIs API
  slug: phenomix-sciences-patient-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-patient-apis-api-openapi.yml
- filename: phenomix-sciences-public-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Public APIs API
  slug: phenomix-sciences-public-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-public-apis-api-openapi.yml
- filename: phenomix-sciences-status-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status apis API
  slug: phenomix-sciences-status-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-apis-api-openapi.yml
- filename: phenomix-sciences-status-simulate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status Simulate API
  slug: phenomix-sciences-status-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-simulate-api-openapi.yml
- filename: phenomix-sciences-subdomain-validate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Subdomain Validate API
  slug: phenomix-sciences-subdomain-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-subdomain-validate-api-openapi.yml
consequence_counts:
  physical: 15
  read: 113
  safety-critical: 3
  write: 67
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Phenomix Sciences Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/admin/password-reset/{reset_token}/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/admin/users/{id}/reset-password/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/user/password-reset/{reset_token}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/account/kit-orders/{kit_order_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/admin/accounts/kit-orders/{id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/admin/accounts/kit-orders/{id}/add_notes/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/activation/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/status-logs/{id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/aiq-report-revison/{report_log_id}/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/aiq-report-revison/{report_log_id}/report-action
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/run-aiq/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/admin/accounts/lab-orders/{order_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/admin/accounts/{account_id}/kit-orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clinic/{clinic_id}/lab-orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/clinic/{clinic_id}/lab-orders/{order_id}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clinics/create-lab-order-by-csv/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/external/tempus/update-lab-order-status/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tempus/status-update/
operation_count: 198
overview: 'Phenomix Sciences exposes 198 API operations that an AI agent could call, of which 85 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 113 read, 67 write, 15 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Phenomix Sciences
provider_slug: phenomix-sciences
slug: phenomix-sciences-agentic-access
source_filename: phenomix-sciences-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/aiq-openapi.json, openapi/ct-openapi.json, openapi/lab-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 198\n  by_action_class:\n    connected: 113\n    acting: 85\n  by_consequence:\n    read: 113\n    write: 67\n    safety-critical: 3\n    physical: 15\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/health-check/\n  method: get\n  operationId: health_check_api_v1_health_check__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/run-workflow/\n  method: post\n  operationId: run_workflow_api_v1_run_workflow__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/run-workflow/{algo_version}/\n  method: post\n  operationId: run_workflow_with_version_api_v1_run_workflow__algo_version___post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workflow-status/{workflow_id}/\n  method: get\n  operationId: get_workflow_status_by_id_api_v1_workflow_status__workflow_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/access-token/\n  method:\
  \ post\n  operationId: client_access_token_api_v1_oauth_access_token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/users/\n  method: get\n  operationId: get_admin_list_api_v1_admin_users__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/users/\n  method: post\n  operationId: add_admin_api_v1_admin_users__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/users/{id}/\n\
  \  method: get\n  operationId: get_admin_details_api_v1_admin_users__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/users/{id}/\n  method: put\n  operationId: update_admin_api_v1_admin_users__id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/users/{id}/\n  method: delete\n  operationId: delete_admin_api_v1_admin_users__id___delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/admin/users/{id}/reset-password/\n  method: put\n  operationId: admin_reset_password_api_v1_admin_users__id__reset_password__put\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/admin/oauth/token/\n  method: post\n  operationId: login_user_token_api_v1_admin_oauth_token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/oauth/refresh-token/\n  method: post\n  operationId: user_refresh_token_api_v1_admin_oauth_refresh_token__post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/auth/logout/\n  method: get\n  operationId: user_logout_api_v1_admin_auth_logout__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/forgot-password/\n  method: post\n  operationId: admin_forgot_password_api_v1_admin_forgot_password__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/password-reset/{reset_token}/\n  method: put\n  operationId:\
  \ admin_reset_password_api_v1_admin_password_reset__reset_token___put\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/admin/user/me/\n  method: get\n  operationId: user_info_api_v1_admin_user_me__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/user/change-password/\n  method: post\n  operationId: change_password_api_v1_admin_user_change_password__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/admin/admin-users-list/\n  method: get\n  operationId: admin_user_list_api_v1_admin_admin_users_list__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/kit-orders/\n  method: post\n  operationId: kit_order_create_by_admin_api_v1_admin_accounts__account_id__kit_orders__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/kit-orders/{id}/\n  method: get\n  operationId: kit_order_details_api_v1_admin_accounts_kit_orders__id___get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kit-orders/{id}/\n  method: put\n  operationId: kit_order_update_by_admin_api_v1_admin_accounts_kit_orders__id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/kit-orders/\n  method: get\n  operationId: fetch_kit_orders_api_v1_admin_accounts_kit_orders__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kit-orders/{id}/add_notes/\n  method: put\n  operationId: kit_order_note_update_by_admin_api_v1_admin_accounts_kit_orders__id__add_notes__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{account_id}/kit-orders-list/\n  method: get\n  operationId: get_kit_order_list_api_v1_admin_accounts__account_id__kit_orders_list__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/status-logs/\n  method: get\n  operationId: get_kit_order_status_logs_api_v1_admin_accounts_kit_orders__kit_order_id__status_logs__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/status-logs/{id}/\n\
  \  method: put\n  operationId: update_kit_order_status_logs_api_v1_admin_accounts_kit_orders__kit_order_id__status_logs__id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/reports/discounted-kit-report/\n  method: get\n  operationId: download_csv_report_api_v1_admin_accounts_reports_discounted_kit_report__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kits/\n  method: get\n  operationId: get_kit_list_api_v1_admin_accounts_kits__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kits/\n  method: post\n  operationId: add_kit_api_v1_admin_accounts_kits__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/kits/{kit_id}/\n  method: get\n  operationId: get_kit_api_v1_admin_accounts_kits__kit_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kits/{kit_id}/\n  method: put\n  operationId: update_kit_api_v1_admin_accounts_kits__kit_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/kits/{kit_id}/\n  method: delete\n  operationId: delete_kit_api_v1_admin_accounts_kits__kit_id___delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/download-sample-kit-csv/\n  method: get\n  operationId: download_kits_csv_api_v1_admin_accounts_download_sample_kit_csv__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kits/add-kits-by-csv/\n  method: post\n  operationId: create_kits_by_csv_api_v1_admin_accounts_kits_add_kits_by_csv__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/kits-count/\n  method: get\n  operationId: kit_orders_kit_count_api_v1_admin_accounts_kit_orders__kit_order_id__kits_count__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/kit-orders/{kit_order_id}/activation/\n  method: post\n  operationId: kit_activation_api_v1_admin_accounts_kit_orders__kit_order_id__activation__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/lab-orders/{order_id}/\n  method: put\n  operationId: update_admin_patient_lab_orders_api_v1_admin_accounts_lab_orders__order_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/lab-orders/\n  method: get\n  operationId: get_admin_lab_orders_api_v1_admin_accounts_lab_orders__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/lab-orders/export/\n  method: get\n  operationId: export_lab_orders_by_admin_api_v1_admin_accounts_lab_orders_export__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/\n  method: get\n  operationId: get_admin_lab_order_detail_api_v1_admin_accounts_lab_orders__lab_order_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/run-aiq/\n  method: post\n  operationId: run_aiq_jobs_api_v1_admin_accounts_lab_orders__lab_order_id__run_aiq__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/lab-orders/{lab_order_id}/status-logs/\n\
  \  method: get\n  operationId: get_admin_lab_order_status_api_v1_admin_accounts_lab_orders__lab_order_id__status_logs__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/lab-order/aiq-report-logs/{lab_order_id}/\n  method: get\n  operationId: get_report_history_logs_api_v1_admin_accounts_lab_order_aiq_report_logs__lab_order_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/providers/\n  method: get\n  operationId: get_provider_list_api_v1_admin_providers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/providers/{id}/\n  method: get\n  operationId: get_provider_detail_api_v1_admin_providers__id___get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/clinics/{clinic_id}/providers/\n  method: get\n  operationId: get_provider_list_dropdown_api_v1_admin_account_clinics__clinic_id__providers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/patients/\n  method: get\n  operationId: get_patient_list_api_v1_admin_accounts__account_id__patients__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/patients/\n  method: post\n  operationId: register_patient_api_v1_admin_accounts__account_id__patients__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{account_id}/patients/{patient_id}/\n  method: get\n  operationId: get_patient_detail_api_v1_admin_accounts__account_id__patients__patient_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/patients/{patient_id}/\n  method: put\n  operationId: update_patient_api_v1_admin_accounts__account_id__patients__patient_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{account_id}/providers/\n\
  \  method: get\n  operationId: get_provider_list_api_v1_admin_accounts__account_id__providers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/add-patient-provider-association/\n  method: put\n  operationId: link_patient_provider_api_v1_admin_accounts__account_id__add_patient_provider_association__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{account_id}/remove-patient-provider-association/\n  method: put\n  operationId: unlink_patient_provider_api_v1_admin_accounts__account_id__remove_patient_provider_association__put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/patients/{patient_id}/providers/\n  method: get\n  operationId: get_patient_provider_api_v1_admin_accounts_patients__patient_id__providers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/clinics/\n  method: get\n  operationId: get_clinics_api_v1_admin_accounts__account_id__clinics__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/clinics/\n  method: post\n  operationId: add_clinic_api_v1_admin_accounts__account_id__clinics__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/clinics/{clinic_id}/\n  method: get\n  operationId: get_clinic_api_v1_admin_accounts_clinics__clinic_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/clinics/{clinic_id}/\n  method: put\n  operationId: update_clinic_api_v1_admin_accounts_clinics__clinic_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/clinics/{clinic_id}/\n\
  \  method: delete\n  operationId: delete_clinic_api_v1_admin_accounts_clinics__clinic_id___delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/clinic-list/\n  method: get\n  operationId: get_clinic_list_api_v1_admin_clinic_list__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/\n  method: get\n  operationId: get_accounts_api_v1_admin_accounts__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/\n  method: post\n  operationId: add_account_api_v1_admin_accounts__post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{account_id}/\n  method: put\n  operationId: update_account_api_v1_admin_accounts__account_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/{id}/\n  method: get\n  operationId: get_account_details_api_v1_admin_accounts__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account-managers/\n  method: get\n  operationId:\
  \ get_accountmanagers_api_v1_admin_account_managers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account-managers/{id}/\n  method: get\n  operationId: get_account_manager_api_v1_admin_account_managers__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account-list/\n  method: get\n  operationId: get_account_list_api_v1_admin_account_list__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{id}/notify/\n  method: get\n  operationId: notify_account_manager_api_v1_admin_accounts__id__notify__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/user/{account_person_id}/notify/\n  method: get\n  operationId: notify_account_user_api_v1_admin_accounts_user__account_person_id__notify__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/account-attribute/{account_id}/\n  method: put\n  operationId: update_account_configuration_api_v1_admin_accounts_account_attribute__account_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/export-lab-order-sample/csv/\n  method: get\n  operationId: lab_order_export_sample_csv_api_v1_admin_export_lab_order_sample_csv__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/accounts/{account_id}/create-user/\n  method: post\n  operationId: create_user_api_v1_admin_accounts__account_id__create_user__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/accounts/account-persons/{account_person_id}/\n  method: put\n  operationId: update_account_person_api_v1_admin_accounts_account_persons__account_person_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/admin/account/account-persons/\n  method: get\n  operationId: get_account_persons_api_v1_admin_account_account_persons__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/account-persons/{account_person_id}/\n  method: get\n  operationId: get_account_person_detail_api_v1_admin_account_account_persons__account_person_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/account-person/{id}/\n  method: delete\n  operationId: delete_account_person_api_v1_admin_account_account_person__id___delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/account/add-care-person-provider/\n  method: post\n  operationId: add_care_person_providers_api_v1_admin_account_add_care_person_provider__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/account/add-care-person-clinic/\n  method: post\n  operationId: add_care_person_clinics_api_v1_admin_account_add_care_person_clinic__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/account/detach-care-person-clinic/\n  method:\
  \ put\n  operationId: detach_care_person_clinics_api_v1_admin_account_detach_care_person_clinic__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/account/detach-care-person-provider/\n  method: put\n  operationId: detach_care_person_providers_api_v1_admin_account_detach_care_person_provider__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/account/care-team-persons/\n  method: get\n  operationId: get_team_care_persons_api_v1_admin_account_care_team_persons__get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/care-team-person-detail-list/{account_person_id}/\n  method: get\n  operationId: get_team_care_person_clinic_wise_detail_api_v1_admin_account_care_team_person_detail_list__account_person_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/care-team-persons/{care_team_person_id}/\n  method: get\n  operationId: get_team_care_persons_detail_api_v1_admin_account_care_team_persons__care_team_person_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/account/user-titles/\n  method: get\n  operationId: get_user_titles_api_v1_admin_account_user_titles__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/partners-list/\n  method: get\n  operationId: get_partner_list_api_v1_admin_partners_list__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/partners/\n  method: get\n  operationId: get_partners_api_v1_admin_partners__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/partners/\n  method: post\n  operationId: create_partner_api_v1_admin_partners__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/admin/partner/{id}\n  method: get\n  operationId: get_partner_details_api_v1_admin_partner__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/partner/{partner_id}/\n  method: put\n  operationId: update_partner_api_v1_admin_partner__partner_id___put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/partner/{partner_id}/\n  method: delete\n  operationId: delete_partner_api_v1_admin_partner__partner_id___delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/admin/partners/product/\n  method: post\n  operationId: create_partner_product_mapping_api_v1_admin_partners_product__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (65 KB total) ---\n# Full source: https://artifacts.apis.io/phenomix-sciences/agentic-access/phenomix-sciences-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/phenomix-sciences/agentic-access/phenomix-sciences-agentic-access.yml
summary_line: 198 operations · 85 acting · 3 human-in-the-loop
tags:
- Company
---
