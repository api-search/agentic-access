---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 35
api_specs:
- filename: nukez-xyz-attest-api-openapi.yml
  format: yaml
  label: Nukez Attest API
  slug: nukez-xyz-attest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-attest-api-openapi.yml
- filename: nukez-xyz-attest-code-api-openapi.yml
  format: yaml
  label: Nukez Attest Code API
  slug: nukez-xyz-attest-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-attest-code-api-openapi.yml
- filename: nukez-xyz-files-api-openapi.yml
  format: yaml
  label: Nukez Files API
  slug: nukez-xyz-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-files-api-openapi.yml
- filename: nukez-xyz-health-api-openapi.yml
  format: yaml
  label: Nukez Health API
  slug: nukez-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-health-api-openapi.yml
- filename: nukez-xyz-jobs-api-openapi.yml
  format: yaml
  label: Nukez Jobs API
  slug: nukez-xyz-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-jobs-api-openapi.yml
- filename: nukez-xyz-keys-api-openapi.yml
  format: yaml
  label: Nukez Keys API
  slug: nukez-xyz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-keys-api-openapi.yml
- filename: nukez-xyz-lockers-v1-api-openapi.yml
  format: yaml
  label: Nukez Lockers V1 API
  slug: nukez-xyz-lockers-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-lockers-v1-api-openapi.yml
- filename: nukez-xyz-nukez-api-openapi.yml
  format: yaml
  label: Nukez Nukez API
  slug: nukez-xyz-nukez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-nukez-api-openapi.yml
- filename: nukez-xyz-operators-api-openapi.yml
  format: yaml
  label: Nukez Operators API
  slug: nukez-xyz-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-operators-api-openapi.yml
- filename: nukez-xyz-owner-viewer-api-openapi.yml
  format: yaml
  label: Nukez Owner Viewer API
  slug: nukez-xyz-owner-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-owner-viewer-api-openapi.yml
- filename: nukez-xyz-price-api-openapi.yml
  format: yaml
  label: Nukez Price API
  slug: nukez-xyz-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-price-api-openapi.yml
- filename: nukez-xyz-public-file-api-openapi.yml
  format: yaml
  label: Nukez Public File API
  slug: nukez-xyz-public-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-public-file-api-openapi.yml
- filename: nukez-xyz-receipts-api-openapi.yml
  format: yaml
  label: Nukez Receipts API
  slug: nukez-xyz-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-receipts-api-openapi.yml
- filename: nukez-xyz-retrieve-api-openapi.yml
  format: yaml
  label: Nukez Retrieve API
  slug: nukez-xyz-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-retrieve-api-openapi.yml
- filename: nukez-xyz-sandbox-ingest-api-openapi.yml
  format: yaml
  label: Nukez Sandbox Ingest API
  slug: nukez-xyz-sandbox-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-sandbox-ingest-api-openapi.yml
- filename: nukez-xyz-short-url-api-openapi.yml
  format: yaml
  label: Nukez Short URL API
  slug: nukez-xyz-short-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-short-url-api-openapi.yml
- filename: nukez-xyz-sponsored-api-openapi.yml
  format: yaml
  label: Nukez Sponsored API
  slug: nukez-xyz-sponsored-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-sponsored-api-openapi.yml
- filename: nukez-xyz-storage-api-openapi.yml
  format: yaml
  label: Nukez Storage API
  slug: nukez-xyz-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-storage-api-openapi.yml
- filename: nukez-xyz-viewer-auth-api-openapi.yml
  format: yaml
  label: Nukez Viewer Auth API
  slug: nukez-xyz-viewer-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nukez-xyz/openapi/nukez-xyz-viewer-auth-api-openapi.yml
consequence_counts:
  physical: 2
  read: 35
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nukez Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/storage/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/storage/signed_provision
operation_count: 71
overview: 'Nukez exposes 71 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 34 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nukez
provider_slug: nukez-xyz
slug: nukez-xyz-agentic-access
source_filename: nukez-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nukez-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 35\n    acting: 36\n  by_consequence:\n    read: 35\n    write: 34\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price\n  method: get\n  operationId: get_price_v1_price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/attest\n\
  \  method: post\n  operationId: storage_attest_v1_storage_attest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/verify\n  method: get\n  operationId: verify_locker_get_v1_storage_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/verify\n  method: post\n  operationId: verify_locker_post_v1_storage_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/retrieve\n  method:\
  \ get\n  operationId: retrieve_attestation_v1_retrieve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/retrieve/payment\n  method: get\n  operationId: retrieve_payment_attestation_v1_retrieve_payment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attest-code\n  method: get\n  operationId: get_attest_code_v1_attest_code_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attest/simulate\n  method: post\n  operationId: attest_simulate_v1_attest_simulate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attest/push\n  method: post\n  operationId: attest_push_v1_attest_push_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attest-code/jwt\n  method: get\n  operationId: attest_code_jwt_v1_attest_code_jwt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receipt_id}\n  method: get\n  operationId: read_receipt_v1_receipts__receipt_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receipt_id}\n  method: head\n  operationId:\
  \ head_receipt_v1_receipts__receipt_id__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receipt_id}/verify\n  method: get\n  operationId: verify_receipt_endpoint_v1_receipts__receipt_id__verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts/{receipt_id}/verify-payment\n  method: get\n  operationId: verify_payment_binding_v1_receipts__receipt_id__verify_payment_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/provision\n  method: post\n  operationId: storage_provision_v1_storage_provision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/signed_provision\n  method: post\n  operationId: signed_storage_provision_v1_storage_signed_provision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/refresh\n  method: post\n  operationId: storage_refresh_v1_storage_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/storage/metadata/{locker_id}\n  method: get\n  operationId: storage_metadata_v1_storage_metadata__locker_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/request\n  method: post\n  operationId: storage_request_v1_storage_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/confirm\n  method: post\n  operationId: storage_confirm_v1_storage_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/merkle-proof\n  method: get\n  operationId: merkle_proof_v1_storage_merkle_proof_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/sponsored-confirm\n  method: post\n  operationId: sponsored_confirm_v1_storage_sponsored_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/storage/sponsored-confirm-batch\n  method: post\n  operationId: sponsored_confirm_batch_v1_storage_sponsored_confirm_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/record\n  method: get\n  operationId: locker_record_v1_lockers__locker_id__record_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/urls\n  method: get\n  operationId: locker_urls_v1_lockers__locker_id__urls_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/files\n  method: post\n  operationId: create_file_v1_lockers__locker_id__files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/files\n  method: get\n  operationId: list_files_v1_lockers__locker_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/files/batch\n  method: post\n  operationId: create_files_batch_v1_lockers__locker_id__files_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/files/{filename}\n  method: get\n  operationId: get_file_v1_lockers__locker_id__files__filename__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/lockers/{locker_id}/files/{filename}\n  method: delete\n  operationId: delete_file_v1_lockers__locker_id__files__filename__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/confirm\n  method: post\n  operationId: confirm_upload_v1_files_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/confirm-batch\n  method: post\n  operationId: confirm_upload_batch_v1_files_confirm_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/fetch-and-store\n  method: post\n  operationId: fetch_and_store_v1_files_fetch_and_store_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/manifest\n  method: get\n  operationId: get_manifest_v1_lockers__locker_id__manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/files/urls\n  method: post\n  operationId: batch_download_urls_v1_lockers__locker_id__files_urls_post\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/operators\n  method: post\n  operationId: add_operator_v1_lockers__locker_id__operators_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/operators/{pubkey}\n  method: delete\n  operationId: remove_operator_v1_lockers__locker_id__operators__pubkey__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/short-url/verify-key\n  method: get\n  operationId: get_short_url_verify_key_v1_short_url_verify_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /f/{token}\n  method: head\n  operationId: resolve_short_url_f__token__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /f/{token}\n  method: delete\n  operationId: resolve_short_url_f__token__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /f/{token}\n  method: put\n  operationId: resolve_short_url_f__token__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /f/{token}\n  method: get\n  operationId: resolve_short_url_f__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/self-verify\n  method: get\n  operationId: self_verify_v1_self_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/recompute-verify\n  method: get\n  operationId: recompute_verify_v1_storage_recompute_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/owner/auth/challenge\n  method: post\n  operationId: owner_auth_challenge_v1_owner_auth_challenge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/owner/auth/login\n  method: post\n  operationId: owner_auth_login_v1_owner_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/owner/lockers\n  method: get\n  operationId: owner_lockers_v1_owner_lockers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/owner/files\n  method: get\n  operationId: owner_files_v1_owner_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/owner/files/viewer-token\n  method: post\n  operationId: owner_viewer_token_v1_owner_files_viewer_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/owner/file/view\n  method: get\n  operationId: owner_file_view_v1_owner_file_view_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/owner/file/text\n  method: get\n  operationId: owner_file_text_v1_owner_file_text_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/viewer/auth/passkey/register/options\n  method: post\n  operationId: register_options_v1_viewer_auth_passkey_register_options_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/viewer/auth/passkey/register/complete\n  method: post\n  operationId: register_complete_v1_viewer_auth_passkey_register_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/viewer/auth/passkey/login/options\n\
  \  method: post\n  operationId: login_options_v1_viewer_auth_passkey_login_options_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/viewer/auth/passkey/login/complete\n  method: post\n  operationId: login_complete_v1_viewer_auth_passkey_login_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lockers/{locker_id}/jobs/finalize-upload\n  method: post\n  operationId: create_finalize_upload_v1_lockers__locker_id__jobs_finalize_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_finalize_upload_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/upload-sessions\n  method: post\n  operationId: start_upload_session_v1_lockers__locker_id__upload_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/upload-sessions/{session_id}\n  method: get\n  operationId: get_upload_session_v1_upload_sessions__session_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upload-sessions/{session_id}/files/{file_id}/parts\n  method: post\n  operationId: append_upload_session_part_v1_upload_sessions__session_id__files__file_id__parts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/upload-sessions/{session_id}/finalize\n  method: post\n  operationId: finalize_upload_session_v1_upload_sessions__session_id__finalize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/upload-sessions/{session_id}/viewer\n  method: get\n  operationId: get_upload_session_viewer_v1_upload_sessions__session_id__viewer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/viewer\n  method: get\n  operationId: get_locker_viewer_v1_lockers__locker_id__viewer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lockers/{locker_id}/ingest/jobs\n  method: post\n  operationId: create_ingest_job_v1_lockers__locker_id__ingest_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/ingest/jobs/{job_id}/files/{file_id}/parts\n  method: post\n  operationId: upload_ingest_part_v1_ingest_jobs__job_id__files__file_id__parts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ingest/jobs/{job_id}/complete\n  method: post\n  operationId: complete_ingest_job_v1_ingest_jobs__job_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/r/{receipt_id}/f/{filename}\n  method: get\n  operationId: public_file_proxy_v1_r__receipt_id__f__filename__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/verification-bundle\n  method: get\n  operationId: verification_bundle_v1_storage_verification_bundle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: signing_keys_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storage/evidence-bundle\n  method: get\n  operationId: evidence_bundle_v1_storage_evidence_bundle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nukez-xyz/agentic-access/nukez-xyz-agentic-access.yml
summary_line: 71 operations · 36 acting
tags:
- AI Agents
- Infrastructure
- Autonomous
- Artificial Intelligence
- Storage
---
