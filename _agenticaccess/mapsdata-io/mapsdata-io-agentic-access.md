---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 46
api_specs:
- filename: mapsdata-io-authentication-api-openapi.yml
  format: yaml
  label: Mapsdata Authentication API
  slug: mapsdata-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-authentication-api-openapi.yml
- filename: mapsdata-io-billing-api-openapi.yml
  format: yaml
  label: Mapsdata Billing API
  slug: mapsdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-billing-api-openapi.yml
- filename: mapsdata-io-businesses-api-openapi.yml
  format: yaml
  label: Mapsdata Businesses API
  slug: mapsdata-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-businesses-api-openapi.yml
- filename: mapsdata-io-categories-api-openapi.yml
  format: yaml
  label: Mapsdata Categories API
  slug: mapsdata-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-categories-api-openapi.yml
- filename: mapsdata-io-config-api-openapi.yml
  format: yaml
  label: Mapsdata Config API
  slug: mapsdata-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-config-api-openapi.yml
- filename: mapsdata-io-developer-api-openapi.yml
  format: yaml
  label: Mapsdata Developer API
  slug: mapsdata-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-developer-api-openapi.yml
- filename: mapsdata-io-feedback-api-openapi.yml
  format: yaml
  label: Mapsdata Feedback API
  slug: mapsdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-feedback-api-openapi.yml
- filename: mapsdata-io-health-api-openapi.yml
  format: yaml
  label: Mapsdata Health API
  slug: mapsdata-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-health-api-openapi.yml
- filename: mapsdata-io-lead-lists-api-openapi.yml
  format: yaml
  label: Mapsdata Lead Lists API
  slug: mapsdata-io-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-lead-lists-api-openapi.yml
- filename: mapsdata-io-locations-api-openapi.yml
  format: yaml
  label: Mapsdata Locations API
  slug: mapsdata-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-locations-api-openapi.yml
- filename: mapsdata-io-mcp-oauth-api-openapi.yml
  format: yaml
  label: Mapsdata MCP OAUTH API
  slug: mapsdata-io-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-mcp-oauth-api-openapi.yml
- filename: mapsdata-io-public-api-api-openapi.yml
  format: yaml
  label: Mapsdata Public API
  slug: mapsdata-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-public-api-api-openapi.yml
- filename: mapsdata-io-webhooks-api-openapi.yml
  format: yaml
  label: Mapsdata Webhooks API
  slug: mapsdata-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-webhooks-api-openapi.yml
- filename: mapsdata-io-workspace-api-openapi.yml
  format: yaml
  label: Mapsdata Workspace API
  slug: mapsdata-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 46
  safety-critical: 2
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Mapsdata Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/developer/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/workspace/invitations/{invitation_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
operation_count: 83
overview: 'Mapsdata exposes 83 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 46 read, 34 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mapsdata
provider_slug: mapsdata-io
slug: mapsdata-io-agentic-access
source_filename: mapsdata-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mapsdata-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 83\n  by_action_class:\n    connected: 46\n    acting: 37\n  by_consequence:\n    read: 46\n    write: 34\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/auth/config\n  method: get\n  operationId: auth_config_api_auth_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/google\n  method: get\n  operationId: start_google_login_api_auth_google_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/google/callback\n  method: get\n  operationId: finish_google_login_api_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/session\n  method: get\n  operationId: session_api_auth_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/signup-conversion\n  method: post\n  operationId: signup_conversion_api_auth_signup_conversion_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: logout_api_auth_logout_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/plans\n  method: get\n  operationId: plans_api_billing_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/account\n  method: get\n  operationId: billing_account_api_billing_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout\n  method: post\n  operationId: checkout_api_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/checkout-confirmation\n  method: get\n  operationId: checkout_confirmation_api_billing_checkout_confirmation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/feedback/validate\n  method: post\n  operationId: validate_cancellation_feedback_api_billing_feedback_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/cancellation-offer\n  method: get\n  operationId: get_cancellation_offer_api_billing_cancellation_offer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/billing/cancellation-offer\n  method: post\n  operationId: accept_cancellation_offer_api_billing_cancellation_offer_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/cancel\n  method: post\n  operationId: cancel_api_billing_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/pause\n  method: post\n  operationId: pause_api_billing_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/resume\n  method: post\n  operationId: resume_api_billing_resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/usage/auto-topup\n  method: post\n  operationId: save_auto_topup_api_billing_usage_auto_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/usage/add-funds\n  method: post\n  operationId:\
  \ add_usage_funds_api_billing_usage_add_funds_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/usage/activity\n  method: get\n  operationId: usage_activity_api_billing_usage_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/webhook\n  method: post\n  operationId: webhook_api_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/config\n  method: get\n  operationId:\
  \ config_api_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/search\n  method: post\n  operationId: create_search_api_lead_lists_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists/enrich\n  method: post\n  operationId: create_dashboard_enrichment_api_lead_lists_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists/enrich/detect-country\n  method:\
  \ post\n  operationId: detect_enrichment_country_api_lead_lists_enrich_detect_country_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists\n  method: get\n  operationId: list_lead_lists_api_lead_lists_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/locations\n  method: get\n  operationId: list_lead_list_locations_api_lead_lists_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}\n  method: get\n  operationId: get_lead_list_api_lead_lists__lead_list_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}\n  method: patch\n  operationId: rename_lead_list_api_lead_lists__lead_list_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists/{lead_list_id}\n  method: delete\n  operationId: delete_lead_list_api_lead_lists__lead_list_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists/{lead_list_id}/enrichment\n  method: post\n\
  \  operationId: enrich_existing_lead_list_api_lead_lists__lead_list_id__enrichment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-lists/{lead_list_id}/progress\n  method: get\n  operationId: get_lead_list_progress_api_lead_lists__lead_list_id__progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}/leads\n  method: get\n  operationId: list_leads_api_lead_lists__lead_list_id__leads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}/stats\n  method: get\n  operationId:\
  \ lead_list_stats_api_lead_lists__lead_list_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}/leads/{lead_id}\n  method: get\n  operationId: get_lead_api_lead_lists__lead_list_id__leads__lead_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-lists/{lead_list_id}/export\n  method: get\n  operationId: export_leads_api_lead_lists__lead_list_id__export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/businesses/search/locations\n  method: get\n  operationId: browse_search_locations_api_businesses_search_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/businesses/search/preview\n  method: post\n  operationId: preview_business_search_api_businesses_search_preview_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/businesses/search\n  method: post\n  operationId: create_business_search_api_businesses_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/businesses/search/{search_id}/progress\n  method: get\n  operationId: business_search_progress_api_businesses_search__search_id__progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/businesses/search/{search_id}/{action}\n  method: post\n  operationId: change_business_search_api_businesses_search__search_id___action__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/locations\n  method: get\n  operationId: autocomplete_locations_api_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: autocomplete_categories_api_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/developer/keys\n  method: get\n  operationId: list_keys_api_developer_keys_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/developer/keys\n  method: post\n  operationId: create_key_api_developer_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/developer/keys/{key_id}/secret\n  method: get\n  operationId: get_key_secret_api_developer_keys__key_id__secret_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/developer/keys/{key_id}\n  method: patch\n  operationId: rename_key_api_developer_keys__key_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/developer/keys/{key_id}\n  method: delete\n  operationId: revoke_key_api_developer_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/developer/analytics\n  method: get\n  operationId: analytics_api_developer_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: get\n  operationId: account_api_v1_account_get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: get\n  operationId: locations_api_v1_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: categories_api_v1_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lead-lists/search\n  method: post\n  operationId: create_search_api_v1_lead_lists_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/search/locations\n\
  \  method: get\n  operationId: business_search_locations_api_v1_businesses_search_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/search/preview\n  method: post\n  operationId: business_search_preview_api_v1_businesses_search_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/search\n  method: post\n  operationId: submit_business_search_api_v1_businesses_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/businesses/search\n  method: get\n  operationId: list_searches_api_v1_businesses_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/search/{search_id}\n  method: get\n  operationId: business_search_status_api_v1_businesses_search__search_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/search/{search_id}/progress\n  method: get\n  operationId: get_business_search_progress_api_v1_businesses_search__search_id__progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/search/{search_id}/results\n  method: get\n  operationId: get_business_search_results_api_v1_businesses_search__search_id__results_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/search/{search_id}/{action}\n  method: post\n  operationId: update_business_search_api_v1_businesses_search__search_id___action__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lead-lists/enrich\n  method: post\n  operationId: create_enrichment_api_v1_lead_lists_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lead-lists\n\
  \  method: get\n  operationId: list_lead_lists_api_v1_lead_lists_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/businesses/{business_id}\n  method: get\n  operationId: get_business_api_v1_businesses__business_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lead-lists/{lead_list_id}\n  method: get\n  operationId: lead_list_status_api_v1_lead_lists__lead_list_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lead-lists/{lead_list_id}/results\n  method: get\n  operationId: lead_list_results_api_v1_lead_lists__lead_list_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/oauth/request\n  method: get\n  operationId: authorization_request_api_mcp_oauth_request_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/oauth/decision\n  method: post\n  operationId: authorization_decision_api_mcp_oauth_decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace\n  method: get\n  operationId: get_workspace_api_workspace_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspace\n  method: patch\n  operationId: rename_workspace_api_workspace_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace/events\n  method: get\n  operationId: workspace_events_api_workspace_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspace/invitations\n  method: post\n  operationId: invite_member_api_workspace_invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace/invitations/{invitation_id}/resend\n  method: post\n  operationId:\
  \ resend_invitation_api_workspace_invitations__invitation_id__resend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace/invitations/{invitation_id}\n  method: delete\n  operationId: revoke_invitation_api_workspace_invitations__invitation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/workspace/members/{member_id}\n  method: patch\n  operationId: update_member_api_workspace_members__member_id__patch\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace/members/{member_id}\n  method: delete\n  operationId: remove_member_api_workspace_members__member_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspace/leave\n  method: post\n  operationId: leave_current_workspace_api_workspace_leave_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/workspace/invitations/preview/{token}\n  method: get\n  operationId: preview_invitation_api_workspace_invitations_preview__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspace/invitations/accept/{token}\n  method: post\n  operationId: join_workspace_api_workspace_invitations_accept__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: submit_feedback_api_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/posthog/errors\n  method: post\n  operationId: posthog_error_alert_api_webhooks_posthog_errors_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health/live\n  method: get\n  operationId: live_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: ready_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: ready_health_ready_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mapsdata-io/agentic-access/mapsdata-io-agentic-access.yml
summary_line: 83 operations · 37 acting · 2 human-in-the-loop
tags:
- Company
- Google Maps
- Lead Generation
- Data Enrichment
- Local Business Data
- Sales Prospecting
- MCP
---
