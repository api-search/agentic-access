---
acting_count: 51
action_class_counts:
  acting: 51
  connected: 34
api_specs:
- filename: kernelscan-io-analysis-api-openapi.yml
  format: yaml
  label: KernelScan Analysis API
  slug: kernelscan-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-analysis-api-openapi.yml
- filename: kernelscan-io-auth-api-openapi.yml
  format: yaml
  label: KernelScan Auth API
  slug: kernelscan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-auth-api-openapi.yml
- filename: kernelscan-io-billing-api-openapi.yml
  format: yaml
  label: KernelScan Billing API
  slug: kernelscan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-billing-api-openapi.yml
- filename: kernelscan-io-cve-candidates-api-openapi.yml
  format: yaml
  label: KernelScan Cve Candidates API
  slug: kernelscan-io-cve-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-cve-candidates-api-openapi.yml
- filename: kernelscan-io-cves-api-openapi.yml
  format: yaml
  label: KernelScan Cves API
  slug: kernelscan-io-cves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-cves-api-openapi.yml
- filename: kernelscan-io-oauth-api-openapi.yml
  format: yaml
  label: KernelScan OAuth API
  slug: kernelscan-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-oauth-api-openapi.yml
- filename: kernelscan-io-products-api-openapi.yml
  format: yaml
  label: KernelScan Products API
  slug: kernelscan-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-products-api-openapi.yml
- filename: kernelscan-io-samples-api-openapi.yml
  format: yaml
  label: KernelScan Samples API
  slug: kernelscan-io-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-samples-api-openapi.yml
- filename: kernelscan-io-security-factors-api-openapi.yml
  format: yaml
  label: KernelScan Security Factors API
  slug: kernelscan-io-security-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-security-factors-api-openapi.yml
- filename: kernelscan-io-support-api-openapi.yml
  format: yaml
  label: KernelScan Support API
  slug: kernelscan-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-support-api-openapi.yml
- filename: kernelscan-io-teams-api-openapi.yml
  format: yaml
  label: KernelScan Teams API
  slug: kernelscan-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kernelscan-io/openapi/kernelscan-io-teams-api-openapi.yml
consequence_counts:
  physical: 2
  read: 34
  safety-critical: 7
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: KernelScan Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/auth/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/auth/feed-url-token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/totp/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/totp/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/oauth/connections/{client_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/teams/me/invitations/{invitation_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout/abandon
operation_count: 85
overview: 'KernelScan exposes 85 API operations that an AI agent could call, of which 51 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 42 write, 2 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KernelScan
provider_slug: kernelscan-io
slug: kernelscan-io-agentic-access
source_filename: kernelscan-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kernelscan-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 85\n  by_action_class:\n    acting: 51\n    connected: 34\n  by_consequence:\n    write: 42\n    read: 34\n    safety-critical: 7\n    physical: 2\n  human_in_the_loop_required: 7\noperations:\n- path: /api/auth/register\n  method: post\n  operationId: register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/request-invitation\n  method: post\n\
  \  operationId: request_invitation_api_auth_request_invitation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/invitations\n  method: get\n  operationId: list_my_invitations_api_auth_invitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/invitations\n  method: post\n  operationId: create_invitation_api_auth_invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/invitations/accept\n\
  \  method: post\n  operationId: accept_team_invitation_api_auth_invitations_accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/refresh\n  method: post\n  operationId: refresh_api_auth_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: logout_api_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/verify-email\n  method: post\n  operationId: verify_email_api_auth_verify_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/resend-verification\n  method: post\n  operationId: resend_verification_api_auth_resend_verification_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/forgot-password\n  method: post\n  operationId: forgot_password_api_auth_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/reset-password\n  method: post\n  operationId: reset_password_api_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/newsletter\n  method: put\n  operationId: set_newsletter_pref_api_auth_newsletter_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/request-tier\n  method: post\n  operationId: request_tier_api_auth_request_tier_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/auth/api-keys\n  method: get\n  operationId: list_api_keys_api_auth_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/api-keys\n  method: post\n  operationId: create_api_key_api_auth_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/account\n  method: delete\n  operationId: delete_account_api_auth_account_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/auth/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_api_auth_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/api-keys/{key_id}/permanent\n  method: delete\n  operationId: purge_api_key_api_auth_api_keys__key_id__permanent_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/feed-url-token\n  method: get\n  operationId: get_feed_url_token_api_auth_feed_url_token_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/feed-url-token\n  method: post\n  operationId: create_or_rotate_feed_url_token_api_auth_feed_url_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/feed-url-token\n  method: delete\n  operationId: revoke_feed_url_token_api_auth_feed_url_token_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/totp/setup\n  method: post\n  operationId:\
  \ totp_setup_api_auth_totp_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/totp/confirm\n  method: post\n  operationId: totp_confirm_api_auth_totp_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login/totp\n  method: post\n  operationId: login_totp_api_auth_login_totp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/totp/disable\n  method: post\n  operationId: totp_disable_api_auth_totp_disable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/totp/backup-codes/regenerate\n  method: post\n  operationId: totp_regenerate_backup_codes_api_auth_totp_backup_codes_regenerate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/totp/forgot\n  method: post\n  operationId: totp_forgot_api_auth_totp_forgot_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/totp/reset\n  method: post\n  operationId: totp_reset_api_auth_totp_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/promo\n  method: get\n  operationId: promo_status_api_promo_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/public\n  method: get\n  operationId: public_stats_api_stats_public_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/versions\n  method: get\n  operationId: versions_api_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analyze\n  method: post\n  operationId: analyze_api_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}\n  method: get\n  operationId:\
  \ job_status_api_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/push-to-dt\n  method: post\n  operationId: push_job_to_dt_api_jobs__job_id__push_to_dt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/download/{job_id}\n  method: get\n  operationId: download_vex_api_download__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/kernel-releases\n  method: get\n  operationId: kernel_releases_api_kernel_releases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves\n  method: get\n  operationId: cve_list_api_cves_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves/featured\n  method: get\n  operationId: cves_featured_api_cves_featured_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves/{cve_id}/timeline\n  method: get\n  operationId: cve_timeline_api_cves__cve_id__timeline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves/{cve_id}/stable-queue\n  method: get\n  operationId: cve_stable_queue_api_cves__cve_id__stable_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cves/{cve_id}/public\n  method: get\n  operationId: cve_public_detail_api_cves__cve_id__public_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/showcase\n  method: get\n  operationId: showcase_api_showcase_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/samples/{distro_slug}/{arch}/vex\n  method: get\n  operationId: sample_vex_api_samples__distro_slug___arch__vex_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/samples/{distro_slug}/{arch}/cves\n  method: get\n  operationId: sample_cves_api_samples__distro_slug___arch__cves_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products\n  method: get\n  operationId: list_products_api_products_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products\n  method: post\n  operationId: create_product_api_products_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products/{product_id}\n  method: get\n  operationId: get_product_api_products__product_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{product_id}\n  method: put\n\
  \  operationId: update_product_api_products__product_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products/{product_id}\n  method: delete\n  operationId: delete_product_api_products__product_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/configs/uploads\n  method: post\n  operationId: upload_config_api_configs_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products/{product_id}/alerts\n  method: get\n  operationId: get_product_alerts_api_products__product_id__alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{product_id}/alerts\n  method: put\n  operationId: update_product_alerts_api_products__product_id__alerts_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/products/{product_id}/vex\n  method: get\n  operationId: product_vex_api_products__product_id__vex_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/teams/me\n  method: get\n  operationId: get_my_team_api_teams_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/teams/me\n  method: patch\n  operationId: update_my_team_api_teams_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/teams/me/members/{user_id}\n  method: delete\n  operationId: remove_my_team_member_api_teams_me_members__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/teams/me/invitations\n  method: post\n  operationId: create_team_invitation_api_teams_me_invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/teams/me/invitations/{invitation_id}/revoke\n  method: post\n  operationId: revoke_team_invitation_api_teams_me_invitations__invitation_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/billing/checkout\n  method: post\n  operationId:\
  \ start_checkout_api_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/checkout/abandon\n  method: post\n  operationId: abandon_signup_checkout_api_billing_checkout_abandon_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/change-plan\n  method: post\n  operationId: change_plan_api_billing_change_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal\n  method: post\n  operationId: open_portal_api_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/cancel\n  method: post\n  operationId: cancel_subscription_api_billing_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/resume\n\
  \  method: post\n  operationId: resume_subscription_api_billing_resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription\n  method: get\n  operationId: get_subscription_state_api_billing_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/webhook\n  method: post\n  operationId: stripe_webhook_api_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/cancellation\n  method: post\n  operationId: submit_cancellation_api_cancellation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/security-factors\n  method: get\n  operationId: list_security_factors_api_security_factors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{product_id}/factors\n  method: get\n  operationId: get_product_factors_api_products__product_id__factors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{product_id}/factor-impact\n  method: get\n  operationId: product_factor_impact_api_products__product_id__factor_impact_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cve-candidates/teaser\n  method: get\n  operationId: cve_candidates_teaser_api_cve_candidates_teaser_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cve-candidates\n  method: get\n  operationId: list_cve_candidates_api_cve_candidates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cve-candidates/{candidate_id}\n  method: get\n  operationId: get_cve_candidate_api_cve_candidates__candidate_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cve-candidates/{candidate_id}/stable-queue\n  method:\
  \ get\n  operationId: get_cve_candidate_stable_queue_api_cve_candidates__candidate_id__stable_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/support/sales-enquiry\n  method: post\n  operationId: submit_sales_enquiry_api_support_sales_enquiry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/support/contact\n  method: post\n  operationId: submit_contact_api_support_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/support/feedback\n  method: post\n  operationId: submit_feedback_api_support_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/authorization-request\n  method: get\n  operationId: describe_authorization_request_api_oauth_authorization_request_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/authorize\n  method: post\n  operationId: grant_authorization_api_oauth_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/connections\n  method: get\n  operationId: list_connections_api_oauth_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/connections/{client_id}\n  method: delete\n  operationId: revoke_connection_api_oauth_connections__client_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/oauth/dcr-setting\n  method: put\n  operationId: set_dcr_setting_api_oauth_dcr_setting_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kernelscan-io/agentic-access/kernelscan-io-agentic-access.yml
summary_line: 85 operations · 51 acting · 7 human-in-the-loop
tags:
- Security
- Linux
- CVE
- Artificial Intelligence
- Vulnerabilities
---
