---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 110
api_specs:
- filename: nomas-fyi-agent-tools-api-openapi.yml
  format: yaml
  label: Nomas Agent Tools API
  slug: nomas-fyi-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-agent-tools-api-openapi.yml
- filename: nomas-fyi-auth-api-openapi.yml
  format: yaml
  label: Nomas Auth API
  slug: nomas-fyi-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-auth-api-openapi.yml
- filename: nomas-fyi-company-facts-api-openapi.yml
  format: yaml
  label: Nomas Company Facts API
  slug: nomas-fyi-company-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-company-facts-api-openapi.yml
- filename: nomas-fyi-dataview-api-openapi.yml
  format: yaml
  label: Nomas Dataview API
  slug: nomas-fyi-dataview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-dataview-api-openapi.yml
- filename: nomas-fyi-export-api-openapi.yml
  format: yaml
  label: Nomas Export API
  slug: nomas-fyi-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-export-api-openapi.yml
- filename: nomas-fyi-failure-to-deliver-ftd-api-openapi.yml
  format: yaml
  label: Nomas Failure to Deliver (FTD) API
  slug: nomas-fyi-failure-to-deliver-ftd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-failure-to-deliver-ftd-api-openapi.yml
- filename: nomas-fyi-filing-filters-api-openapi.yml
  format: yaml
  label: Nomas Filing filters API
  slug: nomas-fyi-filing-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-filing-filters-api-openapi.yml
- filename: nomas-fyi-filings-api-openapi.yml
  format: yaml
  label: Nomas Filings API
  slug: nomas-fyi-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-filings-api-openapi.yml
- filename: nomas-fyi-form-13f-by-institution-api-openapi.yml
  format: yaml
  label: Nomas Form 13F — By Institution API
  slug: nomas-fyi-form-13f-by-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-form-13f-by-institution-api-openapi.yml
- filename: nomas-fyi-form-13f-by-security-api-openapi.yml
  format: yaml
  label: Nomas Form 13F — By Security API
  slug: nomas-fyi-form-13f-by-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-form-13f-by-security-api-openapi.yml
- filename: nomas-fyi-insider-trading-api-openapi.yml
  format: yaml
  label: Nomas Insider Trading API
  slug: nomas-fyi-insider-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-insider-trading-api-openapi.yml
- filename: nomas-fyi-internal-api-openapi.yml
  format: yaml
  label: Nomas Internal API
  slug: nomas-fyi-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-internal-api-openapi.yml
- filename: nomas-fyi-payments-api-openapi.yml
  format: yaml
  label: Nomas Payments API
  slug: nomas-fyi-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-payments-api-openapi.yml
- filename: nomas-fyi-rag-api-openapi.yml
  format: yaml
  label: Nomas RAG API
  slug: nomas-fyi-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-rag-api-openapi.yml
- filename: nomas-fyi-realtime-sec-api-openapi.yml
  format: yaml
  label: Nomas Realtime SEC API
  slug: nomas-fyi-realtime-sec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-realtime-sec-api-openapi.yml
- filename: nomas-fyi-schema-api-openapi.yml
  format: yaml
  label: Nomas Schema API
  slug: nomas-fyi-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-schema-api-openapi.yml
- filename: nomas-fyi-user-security-watchlist-api-openapi.yml
  format: yaml
  label: Nomas User Security Watchlist API
  slug: nomas-fyi-user-security-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomas-fyi/openapi/nomas-fyi-user-security-watchlist-api-openapi.yml
consequence_counts:
  physical: 4
  read: 110
  safety-critical: 4
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Nomas Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/auth/api-keys/{key_id}/revoke/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/password/reset/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/auth/password/reset/confirm/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/internal/mcp-oauth/revoke/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/cancel-subscription/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/create-checkout-session/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/create-coffee-checkout-session/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/create-portal-session/
operation_count: 142
overview: 'Nomas exposes 142 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 110 read, 24 write, 4 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nomas
provider_slug: nomas-fyi
slug: nomas-fyi-agentic-access
source_filename: nomas-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nomas-fyi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 142\n  by_action_class:\n    connected: 110\n    acting: 32\n  by_consequence:\n    read: 110\n    write: 24\n    safety-critical: 4\n    physical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /api/schema/\n  method: get\n  operationId: api_schema_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/tools.json\n  method: get\n  operationId: ai_tools.json_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/auth/account/status/\n  method: get\n  operationId: auth_account_status_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/api-keys/\n  method: post\n  operationId: auth_api_keys_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/api-keys/{key_id}/revoke/\n  method: delete\n  operationId: auth_api_keys_revoke_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/api-keys/{key_id}/stats/\n  method: get\n  operationId: auth_api_keys_stats_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/api-keys/info/\n  method: get\n  operationId: auth_api_keys_info_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/api-keys/list/\n  method: get\n  operationId: auth_api_keys_list_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/filing-filters/\n  method: get\n  operationId: auth_filing_filters_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/filing-filters/{family}/\n  method: put\n  operationId: auth_filing_filters_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/google/\n  method: post\n  operationId: auth_google_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/login/\n  method: post\n  operationId: auth_login_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/logout/\n  method: post\n  operationId: auth_logout_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/mcp-oauth/consent/\n  method: get\n  operationId: auth_mcp_oauth_consent_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/mcp-oauth/consent/decide/\n  method: post\n  operationId: auth_mcp_oauth_consent_decide_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/password/change/\n  method: post\n  operationId: auth_password_change_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/password/reset/\n  method: post\n  operationId: auth_password_reset_create\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/password/reset/confirm/\n  method: post\n  operationId: auth_password_reset_confirm_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/auth/registration/\n  method: post\n  operationId: auth_registration_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/registration/account-confirm-email/{key}/\n  method: post\n  operationId: auth_registration_account_confirm_email_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/registration/resend-email/\n  method: post\n  operationId: auth_registration_resend_email_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/resend-code/\n  method: post\n  operationId: auth_resend_code_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/sessions/\n  method: get\n  operationId: auth_sessions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/sessions/deactivate/\n  method: post\n  operationId: auth_sessions_deactivate_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/sessions/deactivate-others/\n  method: post\n  operationId: auth_sessions_deactivate_others_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/token/refresh/\n  method: post\n  operationId: auth_token_refresh_create\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/token/verify/\n  method: post\n  operationId: auth_token_verify_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/user/\n  method: get\n  operationId: auth_user_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/user/\n  method: put\n  operationId: auth_user_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/user/\n  method: patch\n  operationId: auth_user_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/verify-code/\n  method: post\n  operationId: auth_verify_code_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/watchlist/\n  method: get\n  operationId: auth_watchlist_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/watchlist/add/\n  method: post\n  operationId: auth_watchlist_add_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/watchlist/remove/{issuer_cik}/\n  method: delete\n  operationId: auth_watchlist_remove_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dataview/api/filings\n  method: get\n  operationId: dataview_api_filings_retrieve\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/filings/sitemap\n  method: get\n  operationId: dataview_api_filings_sitemap_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/realtime/sec\n  method: get\n  operationId: dataview_api_realtime_sec_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/companies\n  method: get\n  operationId: dataview_api_sitemap_companies_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/cusips\n  method: get\n  operationId: dataview_api_sitemap_cusips_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/filings\n  method: get\n  operationId: dataview_api_sitemap_filings_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/insider\n  method: get\n  operationId: dataview_api_sitemap_insider_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/insiderFilings\n  method: get\n  operationId: dataview_api_sitemap_insiderFilings_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/insiderPersons\n  method:\
  \ get\n  operationId: dataview_api_sitemap_insiderPersons_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/institutions\n  method: get\n  operationId: dataview_api_sitemap_institutions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/api/sitemap/meta\n  method: get\n  operationId: dataview_api_sitemap_meta_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/companyDetail/{cik}\n  method: get\n  operationId: dataview_companyDetail_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/dataview/companyList\n  method: get\n  operationId: dataview_companyList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/companyView/{concept}/{cik}\n  method: get\n  operationId: dataview_companyView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/conceptDetail/{concept}\n  method: get\n  operationId: dataview_conceptDetail_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/conceptView/{cik}\n  method: get\n  operationId: dataview_conceptView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/dataview/dataset-stats\n  method: get\n  operationId: dataview_dataset_stats_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/debt-coming-due/{cik}\n  method: get\n  operationId: dataview_debt_coming_due_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/debt-schedule/{cik}\n  method: get\n  operationId: dataview_debt_schedule_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/filings/{accession}\n  method: get\n  operationId: dataview_filings_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/dataview/form13f/data/cik/{cik}\n  method: get\n  operationId: dataview_form13f_data_cik_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13f/filingmanagers\n  method: get\n  operationId: dataview_form13f_filingmanagers_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13f/quarters/cik/{cik}\n  method: get\n  operationId: dataview_form13f_quarters_cik_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/availablePeriods\n  method: get\n  operationId: dataview_form13fBus_availablePeriods_retrieve\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/institutionHoldings\n  method: get\n  operationId: dataview_form13fBus_institutionHoldings_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/institutionRanking\n  method: get\n  operationId: dataview_form13fBus_institutionRanking_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/institutionSearch\n  method: get\n  operationId: dataview_form13fBus_institutionSearch_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/securityList\n  method: get\n\
  \  operationId: dataview_form13fBus_securityList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/form13fBus/securityPeriodChart\n  method: get\n  operationId: dataview_form13fBus_securityPeriodChart_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/ftdCompanyInfo/{cusip}\n  method: get\n  operationId: dataview_ftdCompanyInfo_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/ftdCompanyList\n  method: get\n  operationId: dataview_ftdCompanyList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/dataview/ftdView/{cusip}\n  method: get\n  operationId: dataview_ftdView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderCompanyList\n  method: get\n  operationId: dataview_insiderCompanyList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderPersonList\n  method: get\n  operationId: dataview_insiderPersonList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderPersonSeo/{rptownercik}\n  method: get\n  operationId: dataview_insiderPersonSeo_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/dataview/insiderPersonView/{rptownercik}\n  method: get\n  operationId: dataview_insiderPersonView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderPersonView/{rptownercik}/holdings\n  method: get\n  operationId: dataview_insiderPersonView_holdings_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderPersonView/{rptownercik}/holdings/{issuercik}/history\n  method: get\n  operationId: dataview_insiderPersonView_holdings_history_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingAppendix\n  method: get\n  operationId: dataview_insiderTradingAppendix_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingCompanyInfo/{cik}\n  method: get\n  operationId: dataview_insiderTradingCompanyInfo_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}\n  method: get\n  operationId: dataview_insiderTradingView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}/{insiderTable}\n  method: get\n  operationId: dataview_insiderTradingView_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}/{rptownercik}/{insiderTable}\n\
  \  method: get\n  operationId: dataview_insiderTradingView_retrieve_3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}/{rptownercik}/counts\n  method: get\n  operationId: dataview_insiderTradingView_counts_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}/counts\n  method: get\n  operationId: dataview_insiderTradingView_counts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dataview/insiderTradingView/{cik}/owners\n  method: get\n  operationId: dataview_insiderTradingView_owners_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/companies\n  method: get\n  operationId: export_companies_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/company-facts\n  method: get\n  operationId: export_company_facts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/filings-index\n  method: get\n  operationId: export_filings_index_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/form13f-managers\n  method: get\n  operationId: export_form13f_managers_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/formulas\n  method: get\n  operationId: export_formulas_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/ftd-companies\n  method: get\n  operationId: export_ftd_companies_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/insider-appendix\n  method: get\n  operationId: export_insider_appendix_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/manifest\n  method: get\n  operationId: export_manifest_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/export/taxonomy\n  method: get\n  operationId: export_taxonomy_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/internal/mcp-oauth/authorize-start/\n  method: post\n  operationId: internal_mcp_oauth_authorize_start_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/internal/mcp-oauth/introspect/\n  method: post\n  operationId: internal_mcp_oauth_introspect_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/internal/mcp-oauth/register/\n  method: post\n  operationId: internal_mcp_oauth_register_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/internal/mcp-oauth/revoke/\n  method: post\n  operationId: internal_mcp_oauth_revoke_create\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/internal/mcp-oauth/token/\n  method: post\n  operationId: internal_mcp_oauth_token_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/cancel-subscription/\n  method: post\n  operationId: payments_cancel_subscription_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/create-checkout-session/\n  method: post\n  operationId: payments_create_checkout_session_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/create-coffee-checkout-session/\n  method: post\n  operationId: payments_create_coffee_checkout_session_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/create-portal-session/\n  method: post\n  operationId: payments_create_portal_session_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/subscription-status/\n  method: get\n  operationId: payments_subscription_status_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/companyDetail/{cik}\n  method: get\n  operationId: rag_companyDetail_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/companyList\n  method: get\n  operationId: rag_companyList_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/companyView/{concept}/{cik}\n  method: get\n  operationId: rag_companyView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/conceptDetail/{concept}\n  method: get\n  operationId: rag_conceptDetail_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/conceptView/{cik}\n  method: get\n  operationId: rag_conceptView_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/dataset-stats\n  method: get\n  operationId: rag_dataset_stats_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/companies\n  method: get\n  operationId: rag_export_companies_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/rag/export/company-facts\n  method: get\n  operationId: rag_export_company_facts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/filings-index\n  method: get\n  operationId: rag_export_filings_index_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/form13f-managers\n  method: get\n  operationId: rag_export_form13f_managers_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/formulas\n  method: get\n  operationId: rag_export_formulas_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/ftd-companies\n  method: get\n  operationId: rag_export_ftd_companies_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/insider-appendix\n  method: get\n  operationId: rag_export_insider_appendix_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rag/export/manifest\n  method: get\n  operationId: rag_export_manifest_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (38 KB total) ---\n# Full source: https://artifacts.apis.io/nomas-fyi/agentic-access/nomas-fyi-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/nomas-fyi/agentic-access/nomas-fyi-agentic-access.yml
summary_line: 142 operations · 32 acting · 4 human-in-the-loop
tags:
- Finance
- Data
- SEC
- Agents
---
