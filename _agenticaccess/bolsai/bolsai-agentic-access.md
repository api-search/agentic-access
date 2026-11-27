---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 67
api_specs:
- filename: bolsai-admin-api-openapi.yml
  format: yaml
  label: Bolsai Admin API
  slug: bolsai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-admin-api-openapi.yml
- filename: bolsai-api-keys-api-openapi.yml
  format: yaml
  label: Bolsai API Keys API
  slug: bolsai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-api-keys-api-openapi.yml
- filename: bolsai-auth-api-openapi.yml
  format: yaml
  label: Bolsai Auth API
  slug: bolsai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-auth-api-openapi.yml
- filename: bolsai-billing-api-openapi.yml
  format: yaml
  label: Bolsai Billing API
  slug: bolsai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-billing-api-openapi.yml
- filename: bolsai-companies-api-openapi.yml
  format: yaml
  label: Bolsai Companies API
  slug: bolsai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-companies-api-openapi.yml
- filename: bolsai-dividends-api-openapi.yml
  format: yaml
  label: Bolsai Dividends API
  slug: bolsai-dividends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-dividends-api-openapi.yml
- filename: bolsai-feedback-api-openapi.yml
  format: yaml
  label: Bolsai Feedback API
  slug: bolsai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-feedback-api-openapi.yml
- filename: bolsai-fiis-api-openapi.yml
  format: yaml
  label: Bolsai Fiis API
  slug: bolsai-fiis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-fiis-api-openapi.yml
- filename: bolsai-financials-api-openapi.yml
  format: yaml
  label: Bolsai Financials API
  slug: bolsai-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-financials-api-openapi.yml
- filename: bolsai-fundamentals-api-openapi.yml
  format: yaml
  label: Bolsai Fundamentals API
  slug: bolsai-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-fundamentals-api-openapi.yml
- filename: bolsai-health-api-openapi.yml
  format: yaml
  label: Bolsai Health API
  slug: bolsai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-health-api-openapi.yml
- filename: bolsai-macro-api-openapi.yml
  format: yaml
  label: Bolsai Macro API
  slug: bolsai-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-macro-api-openapi.yml
- filename: bolsai-screener-api-openapi.yml
  format: yaml
  label: Bolsai Screener API
  slug: bolsai-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-screener-api-openapi.yml
- filename: bolsai-stocks-api-openapi.yml
  format: yaml
  label: Bolsai Stocks API
  slug: bolsai-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-stocks-api-openapi.yml
- filename: bolsai-oauth-api-openapi.yml
  format: yaml
  label: Bolsai OAUTH API
  slug: bolsai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-oauth-api-openapi.yml
- filename: bolsai-tesouro-api-openapi.yml
  format: yaml
  label: Bolsai Tesouro API
  slug: bolsai-tesouro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolsai/openapi/bolsai-tesouro-api-openapi.yml
consequence_counts:
  physical: 1
  read: 67
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bolsai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
operation_count: 78
overview: 'Bolsai exposes 78 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 67 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bolsai
provider_slug: bolsai
slug: bolsai-agentic-access
source_filename: bolsai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bolsai-admin-api-openapi.yml, openapi/bolsai-api-keys-api-openapi.yml, openapi/bolsai-auth-api-openapi.yml,\n  openapi/bolsai-billing-api-openapi.yml, openapi/bolsai-companies-api-openapi.yml, openapi/bolsai-dividends-api-openapi.yml,\n  openapi/bolsai-feedback-api-openapi.yml, openapi/bolsai-fiis-api-openapi.yml, openapi/bolsai-financials-api-openapi.yml,\n  openapi/bolsai-fundamentals-api-openapi.yml, openapi/bolsai-health-api-openapi.yml, openapi/bolsai-macro-api-openapi.yml,\n  openapi/bolsai-oauth-api-openapi.yml, openapi/bolsai-screener-api-openapi.yml, openapi/bolsai-stocks-api-openapi.yml,\n  openapi/bolsai-tesouro-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations:\
  \ 78\n  by_action_class:\n    connected: 67\n    acting: 11\n  by_consequence:\n    read: 67\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/admin/validation/fii-tickers\n  method: get\n  operationId: validate_fii_tickers_api_v1_admin_validation_fii_tickers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/validation/prices\n  method: get\n  operationId: validate_prices_api_v1_admin_validation_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: list_keys_api_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId:\
  \ create_key_api_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{key_id}/rotate\n  method: post\n  operationId: rotate_key_api_v1_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{key_id}\n  method: delete\n  operationId: delete_key_api_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/playground-token\n  method: get\n  operationId: get_playground_token_api_v1_keys_playground_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys/usage\n  method: get\n  operationId: get_usage_api_v1_keys_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/google\n  method: get\n  operationId: google_login_api_v1_auth_google_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/google/callback\n  method: get\n  operationId: google_callback_api_v1_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/me\n  method: get\n  operationId: get_current_user_api_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/heard-from\n  method: post\n  operationId: set_heard_from_api_v1_auth_heard_from_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/check-admin\n  method: get\n  operationId: check_admin_api_v1_auth_check_admin_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/logout\n  method: get\n\
  \  operationId: logout_api_v1_auth_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/checkout\n  method: get\n  operationId: create_checkout_api_v1_billing_checkout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: create_checkout_api_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal\n  method: get\n  operationId: customer_portal_api_v1_billing_portal_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/webhook\n  method: post\n  operationId: stripe_webhook_api_v1_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{ticker}\n  method: get\n  operationId: getCompanyDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/\n  method: get\n  operationId:\
  \ list_companies_api_v1_companies__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/sectors\n  method: get\n  operationId: list_sectors_api_v1_companies_sectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{ticker}\n  method: get\n  operationId: get_company_api_v1_companies__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dividends/{ticker}\n  method: get\n  operationId: getDividends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dividends/{ticker}\n  method: get\n  operationId: get_dividends_api_v1_dividends__ticker__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback/\n  method: post\n  operationId: submit_feedback_api_v1_feedback__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/mine\n  method: get\n  operationId: my_feedback_api_v1_feedback_mine_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback/{feedback_id}/reply\n  method: post\n  operationId: reply_to_own_feedback_api_v1_feedback__feedback_id__reply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/admin/{feedback_id}/reply\n  method: post\n  operationId: admin_reply_api_v1_feedback_admin__feedback_id__reply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/image/{image_id}\n  method: get\n  operationId: feedback_image_api_v1_feedback_image__image_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback/admin\n  method: get\n  operationId: admin_feedback_api_v1_feedback_admin_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiis/\n  method: get\n  operationId: listFIIs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiis/{ticker}\n  method: get\n  operationId: getFIIDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiis/{ticker}/history\n  method: get\n  operationId: getFIIHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiis/{ticker}/distributions\n  method: get\n  operationId: getFIIDistributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/fiis/\n  method: get\n  operationId: list_fiis_api_v1_fiis__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fiis/screener\n  method: get\n  operationId: screen_fiis_api_v1_fiis_screener_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fiis/{ticker}\n  method: get\n  operationId: get_fii_fundamentals_api_v1_fiis__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fiis/{ticker}/history\n  method: get\n  operationId: get_fii_history_api_v1_fiis__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fiis/{ticker}/distributions\n\
  \  method: get\n  operationId: get_fii_distributions_api_v1_fiis__ticker__distributions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fiis/{ticker}/tenants\n  method: get\n  operationId: get_fii_tenants_api_v1_fiis__ticker__tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financials/{ticker}\n  method: get\n  operationId: getFinancialStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/financials/{ticker}\n  method: get\n  operationId: get_financials_api_v1_financials__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /fundamentals/{ticker}\n  method: get\n  operationId: getFundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fundamentals/{ticker}/history\n  method: get\n  operationId: getFundamentalsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/{ticker}\n  method: get\n  operationId: get_fundamentals_api_v1_fundamentals__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fundamentals/{ticker}/history\n  method: get\n  operationId: get_fundamentals_history_api_v1_fundamentals__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: head\n  operationId: headHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro/\n  method: get\n  operationId: listMacroSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro/{series_name}\n  method: get\n  operationId: getMacroSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/macro/\n  method: get\n  operationId: list_series_api_v1_macro__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/macro/focus/{indicator}\n  method: get\n  operationId: get_focus_api_v1_macro_focus__indicator__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/macro/{series_name}/stats\n  method: get\n  operationId: get_series_stats_api_v1_macro__series_name__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/macro/{series_name}\n  method: get\n  operationId: get_series_api_v1_macro__series_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/api/mcp\n  method: get\n  operationId: protected_resource_for_mcp__well_known_oauth_protected_resource_api_mcp_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/authorize\n  method: get\n  operationId: authorize_api_v1_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/callback\n\
  \  method: get\n  operationId: callback_api_v1_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/token\n  method: post\n  operationId: token_api_v1_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth/register\n  method: post\n  operationId: register_api_v1_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screener/\n  method: get\n\
  \  operationId: screen_stocks_api_v1_screener__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/\n  method: get\n  operationId: listTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{ticker}/quote\n  method: get\n  operationId: getStockQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{ticker}/history\n  method: get\n  operationId: getStockHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{ticker}/stats\n  method: get\n  operationId: getStockStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{ticker}/corporate-events\n  method: get\n  operationId: getStockCorporateEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stocks/{ticker}/ticker-history\n  method: get\n  operationId: getTickerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/\n  method: get\n  operationId: list_tickers_api_v1_stocks__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/corporate-events\n  method: get\n  operationId: all_corporate_events_api_v1_stocks_corporate_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/history\n  method: get\n  operationId: stock_history_api_v1_stocks__ticker__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/quote\n  method: get\n  operationId: stock_quote_api_v1_stocks__ticker__quote_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/stats\n  method: get\n  operationId: stock_stats_api_v1_stocks__ticker__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/corporate-events\n  method: get\n  operationId: stock_corporate_events_api_v1_stocks__ticker__corporate_events_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/ticker-history\n  method: get\n  operationId: ticker_history_api_v1_stocks__ticker__ticker_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tesouro/\n  method: get\n  operationId: list_bonds_api_v1_tesouro__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tesouro/{slug}/history\n  method: get\n  operationId: get_bond_history_api_v1_tesouro__slug__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bolsai/agentic-access/bolsai-agentic-access.yml
summary_line: 78 operations · 11 acting
tags:
- Finance
- Financial Data
- Market Data
- Stocks/equities
- Real Estate Funds
- Dividends
- Fundamentals
- Macroeconomic Data
- Brazil
- Developer Tools
- MCP
- AI Agents
---
