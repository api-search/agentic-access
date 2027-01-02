---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 41
api_specs:
- filename: tradedashboard-eu-api-key-api-openapi.yml
  format: yaml
  label: EU Trade Explorer API Key API
  slug: tradedashboard-eu-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-api-key-api-openapi.yml
- filename: tradedashboard-eu-auth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Auth API
  slug: tradedashboard-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-auth-api-openapi.yml
- filename: tradedashboard-eu-autonomy-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Autonomy API
  slug: tradedashboard-eu-autonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-autonomy-api-openapi.yml
- filename: tradedashboard-eu-concentration-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Concentration API
  slug: tradedashboard-eu-concentration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-concentration-api-openapi.yml
- filename: tradedashboard-eu-dashboard-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Dashboard API
  slug: tradedashboard-eu-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-dashboard-api-openapi.yml
- filename: tradedashboard-eu-oauth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer OAuth API
  slug: tradedashboard-eu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-oauth-api-openapi.yml
- filename: tradedashboard-eu-production-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Production API
  slug: tradedashboard-eu-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-production-api-openapi.yml
- filename: tradedashboard-eu-reference-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reference API
  slug: tradedashboard-eu-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reference-api-openapi.yml
- filename: tradedashboard-eu-reports-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reports API
  slug: tradedashboard-eu-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reports-api-openapi.yml
- filename: tradedashboard-eu-searches-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Searches API
  slug: tradedashboard-eu-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-searches-api-openapi.yml
- filename: tradedashboard-eu-subcodes-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Subcodes API
  slug: tradedashboard-eu-subcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-subcodes-api-openapi.yml
- filename: tradedashboard-eu-theme-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Theme API
  slug: tradedashboard-eu-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-theme-api-openapi.yml
- filename: tradedashboard-eu-volatility-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Volatility API
  slug: tradedashboard-eu-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-volatility-api-openapi.yml
- filename: tradedashboard-eu-vulnerability-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Vulnerability API
  slug: tradedashboard-eu-vulnerability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-vulnerability-api-openapi.yml
consequence_counts:
  physical: 1
  read: 41
  safety-critical: 5
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: EU Trade Explorer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/api-key/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/request-password-reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/oauth/grants/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/vulnerability/trade-intensity
operation_count: 68
overview: 'EU Trade Explorer exposes 68 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 21 write, 1 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EU Trade Explorer
provider_slug: tradedashboard-eu
slug: tradedashboard-eu-agentic-access
source_filename: tradedashboard-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradedashboard-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 41\n    acting: 27\n  by_consequence:\n    read: 41\n    write: 21\n    physical: 1\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /api/reference/countries\n  method: get\n  operationId: get_countries_api_reference_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/language\n  method: get\n  operationId: get_language_api_reference_language_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/validate-customs-code/{customs_code}\n  method: get\n  operationId: validate_customs_code_api_reference_validate_customs_code__customs_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/data-range\n  method: get\n  operationId: get_data_range_api_reference_data_range_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/comext-status\n  method: get\n  operationId: get_comext_status_api_reference_comext_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/chapters\n  method: get\n  operationId: get_chapters_api_reference_chapters_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/subtree/{customs_code}\n  method: get\n  operationId: get_subtree_api_reference_subtree__customs_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/search\n  method: get\n  operationId: search_customs_codes_api_reference_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reference/data-status\n  method: get\n  operationId: get_data_status_api_reference_data_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/overview\n  method: post\n  operationId:\
  \ get_overview_api_descriptive_overview_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/partner-detail\n  method: post\n  operationId: get_partner_detail_api_descriptive_partner_detail_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/reporter-detail\n  method: post\n  operationId: get_reporter_detail_api_descriptive_reporter_detail_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/reporter-benchmark\n  method: post\n  operationId: get_reporter_benchmark_api_descriptive_reporter_benchmark_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/descriptive/map-data\n  method: post\n  operationId: get_map_data_api_descriptive_map_data_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/top-entities\n  method: post\n  operationId: get_top_entities_api_descriptive_top_entities_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/descriptive/subcode-compare\n  method: post\n  operationId: get_subcode_compare_api_descriptive_subcode_compare_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/concentration/concentration\n  method: post\n  operationId: get_concentration_api_concentration_concentration_post\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/concentration/concentration-compare\n  method: post\n  operationId: get_concentration_compare_api_concentration_concentration_compare_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/concentration/concentration-map\n  method: post\n  operationId: get_concentration_map_api_concentration_concentration_map_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/concentration/specialisation\n  method: post\n  operationId: get_specialisation_api_concentration_specialisation_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volatility/volatility\n  method:\
  \ post\n  operationId: get_volatility_api_volatility_volatility_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volatility/pattern-shift\n  method: post\n  operationId: get_pattern_shift_api_volatility_pattern_shift_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volatility/supply-shocks\n  method: post\n  operationId: get_volatility_supply_shocks_api_volatility_supply_shocks_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/volatility/price-shocks\n  method: post\n  operationId: get_volatility_price_shocks_api_volatility_price_shocks_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/vulnerability/net-import-reliance\n  method: post\n  operationId: get_net_import_reliance_api_vulnerability_net_import_reliance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vulnerability/trade-intensity\n  method: post\n  operationId: get_trade_intensity_api_vulnerability_trade_intensity_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vulnerability/export-propensity\n  method: post\n  operationId:\
  \ get_export_propensity_api_vulnerability_export_propensity_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autonomy/subcontracting\n  method: post\n  operationId: get_subcontracting_intensity_api_autonomy_subcontracting_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autonomy/subcontracting-reporters\n  method: post\n  operationId: get_subcontracting_reporters_api_autonomy_subcontracting_reporters_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/production/series\n  method: post\n  operationId: get_production_series_api_production_series_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/production/concentration\n  method: post\n  operationId: get_production_concentration_api_production_concentration_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/theme\n  method: get\n  operationId: get_theme_api_theme_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/theme/custom/{theme_id}.css\n  method: get\n  operationId: get_custom_theme_css_api_theme_custom__theme_id__css_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/theme/custom/{theme_id}\n  method: get\n  operationId: get_custom_theme_api_theme_custom__theme_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/register\n  method: post\n  operationId: auth_register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/verify\n  method: get\n  operationId: auth_verify_api_auth_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/login\n  method: post\n  operationId: auth_login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: auth_logout_api_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: auth_me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/email-prefs\n  method: post\n  operationId: auth_email_prefs_api_auth_email_prefs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/auth/themes\n  method: post\n  operationId: auth_create_theme_api_auth_themes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/themes/{theme_id}\n  method: post\n  operationId: auth_update_theme_api_auth_themes__theme_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/themes/{theme_id}\n  method: delete\n  operationId: auth_delete_theme_api_auth_themes__theme_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/theme-preference\n  method: post\n  operationId: auth_theme_preference_api_auth_theme_preference_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/theme.css\n  method: get\n  operationId: auth_current_theme_css_api_auth_theme_css_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/resend-verification\n  method: post\n  operationId: auth_resend_api_auth_resend_verification_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/request-password-reset\n  method: post\n  operationId: auth_request_reset_api_auth_request_password_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/reset-password\n  method: post\n  operationId: auth_reset_password_api_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n  \
  \    proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/set-lang\n  method: post\n  operationId: auth_set_lang_api_auth_set_lang_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/delete-account\n  method: post\n  operationId: auth_delete_account_api_auth_delete_account_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/searches/recent\n  method: post\n  operationId: searches_add_recent_api_searches_recent_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/searches/saved\n  method: post\n  operationId: searches_save_api_searches_saved_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/searches/saved/{search_id}\n  method: delete\n  operationId: searches_remove_saved_api_searches_saved__search_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/reports/request\n  method: post\n  operationId: reports_request_api_reports_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/requests\n  method: get\n  operationId: reports_requests_api_reports_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/pdf-access\n  method: post\n  operationId: reports_pdf_access_api_reports_pdf_access_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/pdf-confirm\n  method: get\n  operationId: reports_pdf_confirm_api_reports_pdf_confirm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/api-key/generate\n  method: post\n  operationId: auth_generate_api_key_api_api_key_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/api-key/revoke\n  method: post\n  operationId: auth_revoke_api_key_api_api_key_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauth_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: oauth_register_client_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: oauth_authorize_get_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauth_token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: oauth_revoke_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/oauth/client-info\n  method: get\n  operationId: api_oauth_client_info_api_oauth_client_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/oauth/decision\n  method: post\n  operationId: api_oauth_decision_api_oauth_decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/grants\n  method: get\n  operationId: api_oauth_list_grants_api_oauth_grants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/grants/revoke\n  method: post\n  operationId: api_oauth_revoke_grant_api_oauth_grants_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tradedashboard-eu/agentic-access/tradedashboard-eu-agentic-access.yml
summary_line: 68 operations · 27 acting · 5 human-in-the-loop
tags:
- Company
- Trade
- Data
- Eurostat
- Analytics
---
