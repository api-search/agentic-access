---
acting_count: 62
action_class_counts:
  acting: 62
  connected: 51
api_specs:
- filename: geodesic-intelligence-admin-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Admin API
  slug: geodesic-intelligence-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-admin-api-openapi.yml
- filename: geodesic-intelligence-antibody-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Antibody API
  slug: geodesic-intelligence-antibody-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-antibody-api-openapi.yml
- filename: geodesic-intelligence-auth-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Auth API
  slug: geodesic-intelligence-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-auth-api-openapi.yml
- filename: geodesic-intelligence-billing-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Billing API
  slug: geodesic-intelligence-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-billing-api-openapi.yml
- filename: geodesic-intelligence-catalog-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Catalog API
  slug: geodesic-intelligence-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-catalog-api-openapi.yml
- filename: geodesic-intelligence-credit-campaigns-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Credit Campaigns API
  slug: geodesic-intelligence-credit-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-credit-campaigns-api-openapi.yml
- filename: geodesic-intelligence-credits-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Credits API
  slug: geodesic-intelligence-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-credits-api-openapi.yml
- filename: geodesic-intelligence-health-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Health API
  slug: geodesic-intelligence-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-health-api-openapi.yml
- filename: geodesic-intelligence-jobs-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Jobs API
  slug: geodesic-intelligence-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-jobs-api-openapi.yml
- filename: geodesic-intelligence-keys-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Keys API
  slug: geodesic-intelligence-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-keys-api-openapi.yml
- filename: geodesic-intelligence-oauth-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence OAuth API
  slug: geodesic-intelligence-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-oauth-api-openapi.yml
- filename: geodesic-intelligence-organizations-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Organizations API
  slug: geodesic-intelligence-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-organizations-api-openapi.yml
- filename: geodesic-intelligence-pipelines-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Pipelines API
  slug: geodesic-intelligence-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-pipelines-api-openapi.yml
- filename: geodesic-intelligence-quota-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Quota API
  slug: geodesic-intelligence-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-quota-api-openapi.yml
- filename: geodesic-intelligence-uploads-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Uploads API
  slug: geodesic-intelligence-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-uploads-api-openapi.yml
consequence_counts:
  physical: 9
  read: 51
  safety-critical: 6
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Geodesic Intelligence Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/admin/accounts/{subject}/model-access
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/admin/accounts/{subject}/model-grants/{model}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/admin/organizations/{organization_id}/model-access
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout-return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/credits/checkout-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/payment-methods/setup-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/billing/payment-methods/{payment_method_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/payment-methods/{payment_method_id}/default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/organizations/{organization_id}/invitations/{invitation_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/organizations/{organization_id}/owner
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/organizations/{organization_id}/subscription/checkout-session
operation_count: 113
overview: 'Geodesic Intelligence exposes 113 API operations that an AI agent could call, of which 62 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 47 write, 9 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Geodesic Intelligence
provider_slug: geodesic-intelligence
slug: geodesic-intelligence-agentic-access
source_filename: geodesic-intelligence-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/geodesic-intelligence-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 113\n  by_action_class:\n    connected: 51\n    acting: 62\n  by_consequence:\n    read: 51\n    write: 47\n    safety-critical: 6\n    physical: 9\n  human_in_the_loop_required: 6\noperations:\n- path: /api/credits/estimate\n  method: post\n  operationId: estimate_api_credits_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits/ledger\n  method: get\n  operationId: credit_ledger_api_credits_ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits/purchases\n  method: get\n  operationId: purchases_api_credits_purchases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits/usage\n  method: get\n  operationId: usage_api_credits_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/config\n  method: get\n  operationId: auth_config_api_auth_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/register\n  method: post\n  operationId: register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/confirm\n  method: post\n  operationId: confirm_api_auth_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/resend-verification\n  method: post\n  operationId: resend_verification_api_auth_resend_verification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/forgot-password\n  method: post\n  operationId: forgot_password_api_auth_forgot_password_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/reset-password\n  method: post\n  operationId: reset_password_api_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/cognito\n  method: post\n  operationId: cognito_sign_in_api_auth_cognito_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/google\n  method: post\n  operationId: google_sign_in_api_auth_google_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/identity-platform\n  method: post\n  operationId: identity_platform_exchange_api_auth_identity_platform_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/accounts/health\n  method: get\n  operationId: health_api_admin_accounts_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/accounts\n  method: get\n  operationId: list_accounts_api_admin_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/accounts/{subject}/credits\n  method: post\n  operationId: set_account_credits_api_admin_accounts__subject__credits_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/accounts/{subject}/credit-balance\n  method: post\n  operationId: set_account_credit_balance_api_admin_accounts__subject__credit_balance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/accounts/{subject}/credit-grants\n  method: post\n  operationId: grant_account_credits_api_admin_accounts__subject__credit_grants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/accounts/{subject}/model-access\n  method: put\n  operationId: set_account_model_access_api_admin_accounts__subject__model_access_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/accounts/{subject}/model-access\n  method: delete\n  operationId: reset_account_model_access_api_admin_accounts__subject__model_access_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/admin/accounts/{subject}/model-grants/{model}\n  method: delete\n  operationId: revoke_account_model_grant_api_admin_accounts__subject__model_grants__model__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/admin/accounts/{subject}\n  method: delete\n  operationId: delete_account_api_admin_accounts__subject__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/jobs\n  method: get\n  operationId:\
  \ list_jobs_api_admin_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/jobs/stats\n  method: get\n  operationId: job_statistics_api_admin_jobs_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/jobs/{job_id}\n  method: get\n  operationId: get_job_api_admin_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/jobs/{job_id}/h200-placement\n  method: get\n  operationId: h200_placement_api_admin_jobs__job_id__h200_placement_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/pricing\n  method: get\n\
  \  operationId: pricing_view_api_admin_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/credit-campaigns\n  method: get\n  operationId: list_campaigns_api_admin_credit_campaigns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/credit-campaigns\n  method: post\n  operationId: create_campaign_api_admin_credit_campaigns_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/credit-campaigns/{code}\n  method: patch\n  operationId: change_campaign_api_admin_credit_campaigns__code__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/credit-campaigns/{code}/claims\n  method: get\n  operationId: list_claims_api_admin_credit_campaigns__code__claims_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/model-access/default\n  method: get\n  operationId: get_default_api_admin_model_access_default_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/model-access/default\n  method: put\n  operationId: set_default_api_admin_model_access_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/organizations\n  method: get\n  operationId: list_teams_api_admin_organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/organizations/{organization_id}\n  method: get\n  operationId: get_team_api_admin_organizations__organization_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/organizations/{organization_id}/credit-grants\n  method: post\n  operationId: grant_team_credits_api_admin_organizations__organization_id__credit_grants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/organizations/{organization_id}/credit-balance\n  method: post\n  operationId: set_team_credit_balance_api_admin_organizations__organization_id__credit_balance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/organizations/{organization_id}/model-access\n  method: put\n  operationId: set_team_model_access_api_admin_organizations__organization_id__model_access_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/organizations/{organization_id}/model-access\n  method: delete\n  operationId: reset_team_model_access_api_admin_organizations__organization_id__model_access_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/keys\n  method: get\n  operationId: list_keys_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys\n  method: post\n  operationId: create_key_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/{key_id}\n  method: delete\n  operationId: revoke_key_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/models\n  method: get\n  operationId: list_models_api_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/{slug}\n  method: get\n  operationId: get_model_detail_api_models__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/{slug}/pricing\n  method: get\n  operationId: get_model_pricing_api_models__slug__pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/{slug}/readme\n  method: get\n  operationId: get_model_readme_api_models__slug__readme_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/{slug}/presets/{preset_id}/assets/{field_key}\n  method: get\n  operationId: get_preset_asset_api_models__slug__presets__preset_id__assets__field_key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs\n  method: post\n  operationId: create_job_api_jobs_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs\n  method: get\n  operationId: list_jobs_api_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}\n  method: get\n  operationId: get_job_api_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job_api_jobs__job_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}/artifacts/{path}\n  method: get\n  operationId: get_artifact_api_jobs__job_id__artifacts__path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/artifacts/{path}\n  method: head\n  operationId: head_job_artifact_api_jobs__job_id__artifacts__path__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/antibody/framework\n  method: post\n  operationId: annotate_framework_api_antibody_framework_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/billing/access\n  method: get\n  operationId: access_api_billing_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/status\n  method: get\n  operationId: status_api_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/details\n  method: get\n  operationId: details_api_billing_details_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout-session\n  method: post\n  operationId: checkout_session_api_billing_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/credits/checkout-session\n  method: post\n  operationId: credit_checkout_session_api_billing_credits_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal-session\n  method: post\n  operationId: portal_session_api_billing_portal_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription/cancel\n  method: post\n  operationId: cancel_subscription_api_billing_subscription_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription/resume\n  method: post\n  operationId: resume_subscription_api_billing_subscription_resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/payment-methods/setup-intent\n  method: post\n  operationId: payment_method_setup_api_billing_payment_methods_setup_intent_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/payment-methods/{payment_method_id}/default\n  method: post\n  operationId: set_default_payment_method_api_billing_payment_methods__payment_method_id__default_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/payment-methods/{payment_method_id}\n  method: delete\n  operationId: remove_payment_method_api_billing_payment_methods__payment_method_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/checkout-return\n  method: post\n  operationId: checkout_return_api_billing_checkout_return_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/webhook\n  method: post\n  operationId: webhook_api_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription/change-preview\n  method: post\n  operationId: change_preview_api_billing_subscription_change_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription/change\n  method: post\n  operationId: change_plan_api_billing_subscription_change_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription/change\n\
  \  method: delete\n  operationId: cancel_plan_change_api_billing_subscription_change_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pipelines\n  method: get\n  operationId: list_pipelines_api_pipelines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipelines/{name}\n  method: get\n  operationId: get_pipeline_api_pipelines__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs\n  method: post\n  operationId: create_run_api_pipeline_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pipeline-runs\n  method: get\n  operationId: list_runs_api_pipeline_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs/{run_id}\n  method: get\n  operationId: get_run_api_pipeline_runs__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs/{run_id}/target\n  method: get\n  operationId: run_target_api_pipeline_runs__run_id__target_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs/{run_id}/steps/{step_id}/jobs\n\
  \  method: get\n  operationId: step_jobs_api_pipeline_runs__run_id__steps__step_id__jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs/{run_id}/results\n  method: get\n  operationId: run_results_api_pipeline_runs__run_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pipeline-runs/{run_id}/cancel\n  method: post\n  operationId: cancel_run_api_pipeline_runs__run_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/submission-quota\n  method: get\n  operationId: submission_quota_api_submission_quota_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credit-campaigns/{code}/claim\n  method: post\n  operationId: claim_campaign_api_credit_campaigns__code__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/uploads/{blob_id}\n  method: put\n  operationId: redeem_upload_api_uploads__blob_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/clients/novadde-plugin.json\n  method: get\n  operationId:\
  \ novadde_client_api_oauth_clients_novadde_plugin_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/authorize\n  method: get\n  operationId: authorize_api_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/token\n  method: post\n  operationId: token_api_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/revoke\n  method: post\n  operationId: revoke_api_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/oauth/authorizations/{handle}\n  method: get\n  operationId: consent_api_oauth_authorizations__handle__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/authorizations/{handle}/decision\n  method: post\n  operationId: decide_api_oauth_authorizations__handle__decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/grants\n  method: get\n  operationId: connected_apps_api_oauth_grants_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/grants/{grant_id}\n  method: delete\n  operationId: disconnect_api_oauth_grants__grant_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations\n  method: get\n  operationId: list_organizations_api_organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations\n  method: post\n  operationId: create_team_api_organizations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/session\n  method: post\n  operationId: organization_session_api_organizations__organization_id__session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/subscription/checkout-session\n  method: post\n  operationId: restart_team_subscription_api_organizations__organization_id__subscription_checkout_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}\n  method: patch\n  operationId: rename_team_api_organizations__organization_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_id}/members\n  method: get\n  operationId: list_members_api_organizations__organization_id__members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (37 KB total) ---\n# Full source: https://artifacts.apis.io/geodesic-intelligence/agentic-access/geodesic-intelligence-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/geodesic-intelligence/agentic-access/geodesic-intelligence-agentic-access.yml
summary_line: 113 operations · 62 acting · 6 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Drug Discovery
- Biotechnology
- Protein Structure Prediction
- AI Agents
- Machine Learning Models
---
