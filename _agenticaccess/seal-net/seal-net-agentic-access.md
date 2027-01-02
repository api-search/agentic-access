---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 17
api_specs:
- filename: seal-net-abuse-api-openapi.yml
  format: yaml
  label: SEAL Abuse API
  slug: seal-net-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-abuse-api-openapi.yml
- filename: seal-net-billing-api-openapi.yml
  format: yaml
  label: SEAL Billing API
  slug: seal-net-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-billing-api-openapi.yml
- filename: seal-net-clients-api-openapi.yml
  format: yaml
  label: SEAL Clients API
  slug: seal-net-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-clients-api-openapi.yml
- filename: seal-net-intake-api-openapi.yml
  format: yaml
  label: SEAL Intake API
  slug: seal-net-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-intake-api-openapi.yml
- filename: seal-net-lease-api-openapi.yml
  format: yaml
  label: SEAL Lease API
  slug: seal-net-lease-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-lease-api-openapi.yml
- filename: seal-net-letters-api-openapi.yml
  format: yaml
  label: SEAL Letters API
  slug: seal-net-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-letters-api-openapi.yml
- filename: seal-net-seal-api-openapi.yml
  format: yaml
  label: SEAL Seal API
  slug: seal-net-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-seal-api-openapi.yml
- filename: seal-net-upload-api-openapi.yml
  format: yaml
  label: SEAL Upload API
  slug: seal-net-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal-net/openapi/seal-net-upload-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  safety-critical: 6
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: SEAL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /lease/{lease_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /letters/stop/{key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /letters/stop/{key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /seal/{seal_id}/files/{file_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /seal/{seal_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /seal/{seal_id}/share/{share_code}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 53
overview: 'SEAL exposes 53 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 29 write, 1 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SEAL
provider_slug: seal-net
slug: seal-net-agentic-access
source_filename: seal-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/seal-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    acting: 36\n    connected: 17\n  by_consequence:\n    write: 29\n    read: 17\n    safety-critical: 6\n    physical: 1\n  human_in_the_loop_required: 6\noperations:\n- path: /seal\n  method: post\n  operationId: create_seal_seal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/append\n  method: post\n  operationId: append_files_to_seal_seal__seal_id__append_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}\n  method: get\n  operationId: get_seal_seal__seal_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/revoke\n  method: post\n  operationId: revoke_seal_seal__seal_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /seal/{seal_id}/owner\n  method: get\n  operationId: get_seal_as_owner_seal__seal_id__owner_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/otp\n  method: post\n  operationId: verify_otp_seal__seal_id__otp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/nda\n  method: post\n  operationId: accept_nda_seal__seal_id__nda_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/files/{file_id}/revoke\n  method: post\n  operationId: revoke_file_seal__seal_id__files__file_id__revoke_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /seal/{seal_id}/files/{file_id}/access\n  method: patch\n  operationId: update_file_access_settings_seal__seal_id__files__file_id__access_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/download\n  method: get\n  operationId: get_download_url_seal__seal_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /seal/{seal_id}/audit\n  method: get\n  operationId: get_seal_audit_seal__seal_id__audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/audit/download\n  method: get\n  operationId: download_seal_audit_trail_seal__seal_id__audit_download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/blob\n  method: get\n  operationId: get_owner_blob_seal__seal_id__blob_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/blob\n  method: patch\n  operationId: update_owner_blob_seal__seal_id__blob_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/share\n  method: post\n  operationId: create_share_link_seal__seal_id__share_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/share/{share_code}\n  method: get\n  operationId: get_share_blob_seal__seal_id__share__share_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/share/{share_code}/revoke\n  method: post\n  operationId: revoke_share_link_seal__seal_id__share__share_code__revoke_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /seal/{seal_id}/subscriptions\n  method: post\n  operationId: create_subscription_seal__seal_id__subscriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal/{seal_id}/subscriptions\n  method: get\n  operationId: list_subscriptions_seal__seal_id__subscriptions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seal/{seal_id}/subscriptions/{subscription_id}\n  method:\
  \ delete\n  operationId: delete_subscription_seal__seal_id__subscriptions__subscription_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/initiate\n  method: post\n  operationId: initiate_presigned_upload_upload_initiate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/confirm\n  method: post\n  operationId: confirm_presigned_upload_upload_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/status/{seal_id}/{sha256_hex}\n  method: get\n  operationId: get_upload_status_by_hash_upload_status__seal_id___sha256_hex__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload/multipart/init\n  method: post\n  operationId: multipart_init_upload_multipart_init_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/multipart/parts\n  method: post\n  operationId: multipart_parts_batch_upload_multipart_parts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/multipart/status\n  method: get\n  operationId: multipart_status_upload_multipart_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload/multipart/complete\n  method: post\n  operationId: multipart_complete_upload_multipart_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload/multipart/abort\n  method: post\n  operationId: multipart_abort_upload_multipart_abort_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake\n  method: post\n  operationId: create_intake_intake_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake\n  method: get\n  operationId: read_inbox_intake_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake\n  method: delete\n  operationId: dismiss_inbox_item_intake_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/proof\n  method: post\n  operationId: address_proof_intake_proof_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/bundles\n  method: put\n  operationId: put_own_bundle_intake_bundles_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/bundles/{address}\n  method: get\n  operationId: get_bundle_intake_bundles__address__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/close\n  method: post\n  operationId: close_own_address_intake_close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/push-key\n  method: get\n  operationId: push_key_intake_push_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/subscriptions\n  method: post\n  operationId: subscribe_push_intake_subscriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/subscriptions\n  method: delete\n  operationId: unsubscribe_push_intake_subscriptions_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intake/{intake_id}\n  method: get\n  operationId: get_intake_intake__intake_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intake/{intake_id}/fulfil\n  method: post\n  operationId: fulfil_intake_intake__intake_id__fulfil_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lease\n  method: post\n  operationId: create_lease_lease_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lease/status\n  method: post\n  operationId: lease_status_lease_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lease/{lease_id}/revoke\n  method: post\n  operationId: revoke_lease_lease__lease_id__revoke_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /letters/stop/{key}\n  method: get\n  operationId: stop_page_letters_stop__key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /letters/stop/{key}\n  method: post\n  operationId: stop_letters_stop__key__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /letters/stop/{key}\n  method: delete\n  operationId: send_again_letters_stop__key__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /abuse/report\n  method: post\n  operationId: submit_report_abuse_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /abuse/report/confirm\n  method: post\n  operationId: confirm_report_abuse_report_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /abuse/appeal\n  method: post\n  operationId: appeal_block_abuse_appeal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /abuse/review/{report_id}\n  method: get\n  operationId: read_review_abuse_review__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /abuse/review/{report_id}\n  method: post\n  operationId: act_on_review_abuse_review__report_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: create_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients\n  method: get\n  operationId: clients_clients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/seal-net/agentic-access/seal-net-agentic-access.yml
summary_line: 53 operations · 36 acting · 6 human-in-the-loop
tags:
- File Transfer
- Encrypted Sharing
- AI Agents
- Secure Document Sharing
- CLI
- SDK
---
