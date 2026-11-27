---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 37
api_specs:
- filename: legaldatahunter-com-admin-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Admin API
  slug: legaldatahunter-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-admin-api-openapi.yml
- filename: legaldatahunter-com-api-keys-api-openapi.yml
  format: yaml
  label: Legal Data Hunter API Keys API
  slug: legaldatahunter-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-api-keys-api-openapi.yml
- filename: legaldatahunter-com-auth-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Auth API
  slug: legaldatahunter-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-auth-api-openapi.yml
- filename: legaldatahunter-com-billing-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Billing API
  slug: legaldatahunter-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-billing-api-openapi.yml
- filename: legaldatahunter-com-contributors-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Contributors API
  slug: legaldatahunter-com-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-contributors-api-openapi.yml
- filename: legaldatahunter-com-discover-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Discover API
  slug: legaldatahunter-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-discover-api-openapi.yml
- filename: legaldatahunter-com-documents-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Documents API
  slug: legaldatahunter-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-documents-api-openapi.yml
- filename: legaldatahunter-com-oauth-api-openapi.yml
  format: yaml
  label: Legal Data Hunter OAuth API
  slug: legaldatahunter-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-oauth-api-openapi.yml
- filename: legaldatahunter-com-resolve-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Resolve API
  slug: legaldatahunter-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-resolve-api-openapi.yml
- filename: legaldatahunter-com-search-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Search API
  slug: legaldatahunter-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-search-api-openapi.yml
- filename: legaldatahunter-com-stats-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Stats API
  slug: legaldatahunter-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-stats-api-openapi.yml
- filename: legaldatahunter-com-team-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Team API
  slug: legaldatahunter-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-team-api-openapi.yml
- filename: legaldatahunter-com-usage-api-openapi.yml
  format: yaml
  label: Legal Data Hunter Usage API
  slug: legaldatahunter-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legaldatahunter-com/openapi/legaldatahunter-com-usage-api-openapi.yml
consequence_counts:
  physical: 3
  read: 37
  safety-critical: 4
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Legal Data Hunter Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/password-reset/confirm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/password-reset/request
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/team/invites/{invite_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/credit-topups/checkout
operation_count: 72
overview: 'Legal Data Hunter exposes 72 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 28 write, 3 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Legal Data Hunter
provider_slug: legaldatahunter-com
slug: legaldatahunter-com-agentic-access
source_filename: legaldatahunter-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/legaldatahunter-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 37\n    acting: 35\n  by_consequence:\n    read: 37\n    write: 28\n    safety-critical: 4\n    physical: 3\n  human_in_the_loop_required: 4\noperations:\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{country}/{source_name}/{source_id}\n  method: get\n  operationId: get_document_v1_documents__country___source_name___source_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{country}/{source_name}\n  method: get\n  operationId: get_document_by_query_v1_documents__country___source_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/resolve\n  method: post\n  operationId: resolve_v1_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve/coverage\n  method: get\n  operationId: resolve_coverage_v1_resolve_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/countries\n\
  \  method: get\n  operationId: list_countries_v1_discover_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/countries/{country_code}/sources\n  method: get\n  operationId: list_sources_v1_discover_countries__country_code__sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/sources/{source}/filters\n  method: get\n  operationId: get_filters_v1_discover_sources__source__filters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/courts\n  method: get\n  operationId: list_courts_v1_discover_courts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: get_stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/manifest\n  method: get\n  operationId: get_manifest_v1_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contributors\n  method: get\n  operationId: get_contributors_v1_contributors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/legal-acceptance\n  method: post\n  operationId: accept_current_legal_bundle_auth_legal_acceptance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email-change/request\n  method: post\n  operationId: request_email_change_auth_email_change_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email-change/confirm\n  method: post\n  operationId: confirm_email_change_auth_email_change_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/password-reset/request\n  method: post\n  operationId: request_password_reset_auth_password_reset_request_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/password-reset/confirm\n  method: post\n  operationId: confirm_password_reset_auth_password_reset_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/register\n  method: post\n  operationId: register_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/password-authorize\n  method: post\n  operationId: password_authorize_auth_password_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/dev-login\n  method: post\n  operationId: dev_login_auth_dev_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/github\n  method: get\n  operationId: github_login_auth_github_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/github/callback\n  method: get\n  operationId: github_callback_auth_github_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google\n  method: get\n  operationId: google_login_auth_google_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google/callback\n  method: get\n  operationId: google_callback_auth_google_callback_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/microsoft\n  method: get\n  operationId: microsoft_login_auth_microsoft_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/microsoft/callback\n  method: get\n  operationId: microsoft_callback_auth_microsoft_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/me\n  method: get\n  operationId: me_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/me\n  method: delete\n  operationId: delete_me_auth_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: get\n  operationId: list_keys_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: revoke_key_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/billing/team-upgrade\n  method: post\n  operationId: team_upgrade_v1_billing_team_upgrade_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/plan-upgrade\n  method: post\n  operationId: plan_upgrade_v1_billing_plan_upgrade_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/plans\n  method: get\n  operationId:\
  \ list_plans_v1_billing_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/audience\n  method: post\n  operationId: set_pricing_audience_v1_billing_audience_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout/verify\n  method: post\n  operationId: verify_checkout_v1_billing_checkout_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/billing/promo\n  method: get\n  operationId: get_promo_status_v1_billing_promo_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: create_checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/credit-topups/auto\n  method: get\n  operationId: get_auto_topup_v1_billing_credit_topups_auto_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/credit-topups/auto\n  method:\
  \ put\n  operationId: set_auto_topup_v1_billing_credit_topups_auto_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/credit-topups/checkout\n  method: post\n  operationId: create_credit_topup_checkout_v1_billing_credit_topups_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: get\n  operationId: billing_portal_v1_billing_portal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/portal\n  method: post\n  operationId: billing_portal_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/status\n  method: get\n  operationId: billing_status_v1_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/webhooks\n  method: post\n  operationId: stripe_webhook_v1_billing_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhooks/us\n  method: post\n  operationId: stripe_us_webhook_v1_billing_webhooks_us_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team\n  method: get\n  operationId: get_team_v1_team_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/invites\n  method: post\n  operationId: create_invites_v1_team_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/team/domains\n  method: put\n  operationId: set_allowed_domains_v1_team_domains_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invites/{invite_id}\n  method: delete\n  operationId: revoke_invite_v1_team_invites__invite_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/team/join\n  method: post\n  operationId: join_workspace_v1_team_join_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/members/{member_user_id}\n  method: delete\n  operationId: remove_member_v1_team_members__member_user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/seats\n  method: post\n  operationId: update_seats_v1_team_seats_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/stats\n\
  \  method: get\n  operationId: admin_stats_v1_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/users\n  method: get\n  operationId: admin_users_v1_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/users/{user_id}/endpoints\n  method: get\n  operationId: admin_user_endpoints_v1_admin_users__user_id__endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/users/{user_id}\n  method: patch\n  operationId: update_user_v1_admin_users__user_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/users/{user_id}\n  method: delete\n  operationId: delete_user_v1_admin_users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/feedback\n  method: get\n  operationId: admin_feedback_v1_admin_feedback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/feedback/{report_id}\n  method: patch\n  operationId: update_feedback_v1_admin_feedback__report_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/feedback/{report_id}/mark-forwarded\n  method: post\n  operationId: mark_feedback_forwarded_v1_admin_feedback__report_id__mark_forwarded_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage/me\n  method: get\n  operationId: my_usage_v1_usage_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauth_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server/{path}\n  method: get\n  operationId: oauth_metadata_path__well_known_oauth_authorization_server__path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource_metadata_mcp__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /.well-known/oauth-protected-resource/sse\n  method: get\n  operationId: protected_resource_metadata_sse__well_known_oauth_protected_resource_sse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/{path}\n  method: get\n  operationId: protected_resource_metadata_path__well_known_oauth_protected_resource__path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: oauth_register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n\
  \  method: get\n  operationId: oauth_authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauth_token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/legaldatahunter-com/agentic-access/legaldatahunter-com-agentic-access.yml
summary_line: 72 operations · 35 acting · 4 human-in-the-loop
tags:
- Legal Tech
- Data
- Search
- Artificial Intelligence
- Law
---
