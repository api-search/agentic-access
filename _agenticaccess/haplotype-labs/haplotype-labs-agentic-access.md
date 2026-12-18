---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 22
api_specs:
- filename: haplotype-labs-billing-api-openapi.yml
  format: yaml
  label: Haplotype Labs Billing API
  slug: haplotype-labs-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-billing-api-openapi.yml
- filename: haplotype-labs-biobank-api-openapi.yml
  format: yaml
  label: Haplotype Labs Biobank API
  slug: haplotype-labs-biobank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-biobank-api-openapi.yml
- filename: haplotype-labs-chat-api-openapi.yml
  format: yaml
  label: Haplotype Labs Chat API
  slug: haplotype-labs-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-chat-api-openapi.yml
- filename: haplotype-labs-connect-api-openapi.yml
  format: yaml
  label: Haplotype Labs Connect API
  slug: haplotype-labs-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-connect-api-openapi.yml
- filename: haplotype-labs-feature-api-openapi.yml
  format: yaml
  label: Haplotype Labs Feature API
  slug: haplotype-labs-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-feature-api-openapi.yml
- filename: haplotype-labs-file-api-openapi.yml
  format: yaml
  label: Haplotype Labs File API
  slug: haplotype-labs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-file-api-openapi.yml
- filename: haplotype-labs-member-api-openapi.yml
  format: yaml
  label: Haplotype Labs Member API
  slug: haplotype-labs-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-member-api-openapi.yml
- filename: haplotype-labs-meta-api-openapi.yml
  format: yaml
  label: Haplotype Labs Meta API
  slug: haplotype-labs-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-meta-api-openapi.yml
- filename: haplotype-labs-pgs-api-openapi.yml
  format: yaml
  label: Haplotype Labs Pgs API
  slug: haplotype-labs-pgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-pgs-api-openapi.yml
- filename: haplotype-labs-report-api-openapi.yml
  format: yaml
  label: Haplotype Labs Report API
  slug: haplotype-labs-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-report-api-openapi.yml
- filename: haplotype-labs-sample-api-openapi.yml
  format: yaml
  label: Haplotype Labs Sample API
  slug: haplotype-labs-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-sample-api-openapi.yml
- filename: haplotype-labs-support-api-openapi.yml
  format: yaml
  label: Haplotype Labs Support API
  slug: haplotype-labs-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-support-api-openapi.yml
- filename: haplotype-labs-upload-api-openapi.yml
  format: yaml
  label: Haplotype Labs Upload API
  slug: haplotype-labs-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-upload-api-openapi.yml
- filename: haplotype-labs-user-api-openapi.yml
  format: yaml
  label: Haplotype Labs User API
  slug: haplotype-labs-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-user-api-openapi.yml
consequence_counts:
  physical: 3
  read: 22
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Haplotype Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/chat/{conversation_id}/message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/user/wgs-interest
operation_count: 45
overview: 'Haplotype Labs exposes 45 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 20 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Haplotype Labs
provider_slug: haplotype-labs
slug: haplotype-labs-agentic-access
source_filename: haplotype-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/haplotype-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 22\n    acting: 23\n  by_consequence:\n    read: 22\n    write: 20\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: health_ready_health_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /health/upstream\n  method: get\n  operationId: health_upstream_health_upstream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/info\n  method: get\n  operationId: get_user_info_api_v1_user_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/info\n  method: patch\n  operationId: update_user_info_api_v1_user_info_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/setup\n  method: post\n  operationId: complete_setup_api_v1_user_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/analytics-consent\n  method: put\n  operationId: set_analytics_consent_api_v1_user_analytics_consent_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/wgs-interest\n  method: post\n  operationId: submit_wgs_interest_api_v1_user_wgs_interest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/user/wgs-interest\n  method: delete\n  operationId: withdraw_wgs_interest_api_v1_user_wgs_interest_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user\n  method: delete\n  operationId: delete_account_api_v1_user_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/authorized-application\n  method: get\n  operationId: list_authorized_applications_api_v1_user_authorized_application_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/authorized-application/{application_id}\n  method: delete\n  operationId: delete_authorized_application_api_v1_user_authorized_application__application_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connect/return-address\n  method: get\n  operationId: get_return_address_api_v1_connect_return_address_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connect/arrival\n  method: post\n  operationId: post_arrival_api_v1_connect_arrival_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/support/identity\n  method: get\n  operationId: support_identity_api_v1_support_identity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feature\n  method: get\n  operationId: list_features_api_v1_feature_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sample\n  method: get\n  operationId: list_samples_api_v1_sample_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sample/{sample_external_id}\n\
  \  method: get\n  operationId: get_sample_api_v1_sample__sample_external_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sample/{sample_external_id}\n  method: delete\n  operationId: delete_sample_api_v1_sample__sample_external_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sample/{sample_external_id}/file\n  method: get\n  operationId: list_files_api_v1_sample__sample_external_id__file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sample/{sample_external_id}/file/{file_id}/download-link\n  method:\
  \ post\n  operationId: create_download_link_api_v1_sample__sample_external_id__file__file_id__download_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload\n  method: post\n  operationId: create_upload_api_v1_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/{upload_id}/fail\n  method: post\n  operationId: fail_upload_api_v1_upload__upload_id__fail_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/member\n  method: get\n  operationId: list_members_api_v1_member_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/member/{member_id}\n  method: patch\n  operationId: update_member_api_v1_member__member_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pgs-catalog\n  method: get\n  operationId: search_pgs_catalog_api_v1_pgs_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/pgs-catalog/category\n  method: get\n  operationId: list_pgs_categories_api_v1_pgs_catalog_category_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/member/{member_id}/score\n  method: get\n  operationId: list_member_scores_api_v1_member__member_id__score_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/member/{member_id}/run\n  method: post\n  operationId: create_run_api_v1_member__member_id__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/member/{member_id}/run/{run_id}\n\
  \  method: get\n  operationId: get_run_api_v1_member__member_id__run__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/plan\n  method: get\n  operationId: get_plan_api_v1_billing_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: create_checkout_api_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal\n  method: post\n  operationId: create_portal_api_v1_billing_portal_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/consent\n  method: post\n  operationId: grant_consent_api_v1_chat_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat\n  method: get\n  operationId: list_conversations_api_v1_chat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chat\n  method: post\n  operationId: create_conversation_api_v1_chat_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat\n  method: delete\n  operationId: delete_all_conversations_api_v1_chat_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/{conversation_id}\n  method: get\n  operationId: get_conversation_api_v1_chat__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chat/{conversation_id}\n  method: delete\n  operationId: delete_conversation_api_v1_chat__conversation_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/{conversation_id}/message\n  method: post\n  operationId: send_message_api_v1_chat__conversation_id__message_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/chat/{conversation_id}/tool-confirmation\n  method: post\n  operationId: confirm_tool_api_v1_chat__conversation_id__tool_confirmation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/biobank_request\n  method: get\n  operationId: list_biobank_requests_api_v1_biobank_request_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/biobank_request\n  method: post\n  operationId: submit_biobank_request_api_v1_biobank_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/biobank_request/{request_id}\n  method: get\n  operationId: get_biobank_request_api_v1_biobank_request__request_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/report\n  method: get\n  operationId: get_report_api_v1_report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/haplotype-labs/agentic-access/haplotype-labs-agentic-access.yml
summary_line: 45 operations · 23 acting
tags:
- Company
- Genetics
- Genomics
- Population Genetics
- Polygenic Risk Scores
- Healthcare
- Bioinformatics
- Y Combinator
---
