---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 14
api_specs:
- filename: screenveritai-com-account-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Account API
  slug: screenveritai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-account-api-openapi.yml
- filename: screenveritai-com-api-keys-api-openapi.yml
  format: yaml
  label: ScreenVeritAI API Keys API
  slug: screenveritai-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-api-keys-api-openapi.yml
- filename: screenveritai-com-batch-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Batch API
  slug: screenveritai-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-batch-api-openapi.yml
- filename: screenveritai-com-business-verification-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Business Verification API
  slug: screenveritai-com-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-business-verification-api-openapi.yml
- filename: screenveritai-com-coverage-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Coverage API
  slug: screenveritai-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-coverage-api-openapi.yml
- filename: screenveritai-com-crypto-address-screening-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Crypto Address Screening API
  slug: screenveritai-com-crypto-address-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-crypto-address-screening-api-openapi.yml
- filename: screenveritai-com-health-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Health API
  slug: screenveritai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-health-api-openapi.yml
- filename: screenveritai-com-search-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Search API
  slug: screenveritai-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-search-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ScreenVeritAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys/{key_id}
operation_count: 22
overview: 'ScreenVeritAI exposes 22 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScreenVeritAI
provider_slug: screenveritai-com
slug: screenveritai-com-agentic-access
source_filename: screenveritai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/screenveritai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 8\n    connected: 14\n  by_consequence:\n    write: 7\n    read: 14\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /keys\n  method: post\n  operationId: create_api_key_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: get\n  operationId: list_api_keys_keys_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /keys/{key_id}/usage\n  method: get\n  operationId: get_api_key_usage_keys__key_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys/{key_id}/logs\n  method: get\n  operationId: get_api_key_logs_keys__key_id__logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: create_search_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: get\n  operationId: list_searches_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{search_id}\n  method: get\n  operationId: get_search_search__search_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/{search_id}\n  method: delete\n  operationId: delete_search_search__search_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch\n  method: post\n  operationId: create_batch_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch\n  method: get\n  operationId: list_batches_batch_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{job_id}\n  method: get\n  operationId: get_batch_batch__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /batch/{job_id}/rows\n  method: get\n  operationId: list_batch_rows_batch__job_id__rows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{job_id}/export\n  method: get\n  operationId: export_batch_batch__job_id__export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get_account_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/credits\n  method: get\n  operationId: get_credits_account_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId:\
  \ get_coverage_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /business-verification/vies\n  method: post\n  operationId: vies_business_verification_vies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /business-verification/peppol\n  method: post\n  operationId: peppol_business_verification_peppol_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crypto-address/checks\n  method: post\n  operationId: create_check_crypto_address_checks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crypto-address/checks/{check_id}\n  method: get\n  operationId: get_check_crypto_address_checks__check_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/screenveritai-com/agentic-access/screenveritai-com-agentic-access.yml
summary_line: 22 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- RegTech
- Sanctions
- Compliance
- Screening
---
