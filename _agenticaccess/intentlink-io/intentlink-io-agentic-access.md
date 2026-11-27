---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 37
api_specs:
- filename: intentlink-io-advertisers-api-openapi.yml
  format: yaml
  label: IntentLink Advertisers API
  slug: intentlink-io-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-advertisers-api-openapi.yml
- filename: intentlink-io-auth-api-openapi.yml
  format: yaml
  label: IntentLink Auth API
  slug: intentlink-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-auth-api-openapi.yml
- filename: intentlink-io-conversions-api-openapi.yml
  format: yaml
  label: IntentLink Conversions API
  slug: intentlink-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-conversions-api-openapi.yml
- filename: intentlink-io-dashboard-api-openapi.yml
  format: yaml
  label: IntentLink Dashboard API
  slug: intentlink-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-dashboard-api-openapi.yml
- filename: intentlink-io-event-search-api-openapi.yml
  format: yaml
  label: IntentLink Event Search API
  slug: intentlink-io-event-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-event-search-api-openapi.yml
- filename: intentlink-io-events-api-openapi.yml
  format: yaml
  label: IntentLink Events API
  slug: intentlink-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-events-api-openapi.yml
- filename: intentlink-io-health-api-openapi.yml
  format: yaml
  label: IntentLink Health API
  slug: intentlink-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-health-api-openapi.yml
- filename: intentlink-io-job-api-openapi.yml
  format: yaml
  label: IntentLink Job API
  slug: intentlink-io-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-job-api-openapi.yml
- filename: intentlink-io-platform-api-openapi.yml
  format: yaml
  label: IntentLink Platform API
  slug: intentlink-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-platform-api-openapi.yml
- filename: intentlink-io-product-recommendations-api-openapi.yml
  format: yaml
  label: IntentLink Product Recommendations API
  slug: intentlink-io-product-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-product-recommendations-api-openapi.yml
- filename: intentlink-io-recommendations-api-openapi.yml
  format: yaml
  label: IntentLink Recommendations API
  slug: intentlink-io-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-recommendations-api-openapi.yml
- filename: intentlink-io-root-api-openapi.yml
  format: yaml
  label: IntentLink Root API
  slug: intentlink-io-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-root-api-openapi.yml
- filename: intentlink-io-shopping-search-api-openapi.yml
  format: yaml
  label: IntentLink Shopping Search API
  slug: intentlink-io-shopping-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-shopping-search-api-openapi.yml
- filename: intentlink-io-stripe-webhooks-api-openapi.yml
  format: yaml
  label: IntentLink Stripe Webhooks API
  slug: intentlink-io-stripe-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-stripe-webhooks-api-openapi.yml
- filename: intentlink-io-travel-search-api-openapi.yml
  format: yaml
  label: IntentLink Travel Search API
  slug: intentlink-io-travel-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-travel-search-api-openapi.yml
- filename: intentlink-io-user-agents-api-openapi.yml
  format: yaml
  label: IntentLink User Agents API
  slug: intentlink-io-user-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-user-agents-api-openapi.yml
- filename: intentlink-io-user-clicks-api-openapi.yml
  format: yaml
  label: IntentLink User Clicks API
  slug: intentlink-io-user-clicks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-user-clicks-api-openapi.yml
- filename: intentlink-io-user-commissions-api-openapi.yml
  format: yaml
  label: IntentLink User Commissions API
  slug: intentlink-io-user-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-user-commissions-api-openapi.yml
- filename: intentlink-io-user-withdrawals-api-openapi.yml
  format: yaml
  label: IntentLink User Withdrawals API
  slug: intentlink-io-user-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intentlink-io/openapi/intentlink-io-user-withdrawals-api-openapi.yml
consequence_counts:
  physical: 2
  read: 37
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IntentLink Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/user/withdrawals/payout-account/login-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/user/withdrawals/payout-account/onboarding-link
operation_count: 64
overview: 'IntentLink exposes 64 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 25 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IntentLink
provider_slug: intentlink-io
slug: intentlink-io-agentic-access
source_filename: intentlink-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/intentlink-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    connected: 37\n    acting: 27\n  by_consequence:\n    read: 37\n    write: 25\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/keycloak\n  method: get\n  operationId: get_keycloak_config_api_v1_auth_keycloak_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard\n  method: get\n  operationId: get_dashboard_report_api_v1_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/advertisers\n  method: get\n  operationId: list_advertisers_api_v1_advertisers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/advertisers/{advertiser_id}/block\n  method: post\n  operationId: block_advertiser_api_v1_advertisers__advertiser_id__block_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/advertisers/{advertiser_id}/unblock\n\
  \  method: post\n  operationId: unblock_advertiser_api_v1_advertisers__advertiser_id__unblock_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/agents\n  method: post\n  operationId: create_user_agent_api_v1_user_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/agents\n  method: get\n  operationId: list_user_agents_api_v1_user_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/user/agents/report\n  method: get\n  operationId: get_user_agent_report_api_v1_user_agents_report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/agents/{user_agent_id}\n  method: get\n  operationId: get_user_agent_api_v1_user_agents__user_agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/agents/{user_agent_id}\n  method: patch\n  operationId: update_user_agent_api_v1_user_agents__user_agent_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/clicks\n  method: get\n\
  \  operationId: list_user_clicks_api_v1_user_clicks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/commissions\n  method: get\n  operationId: list_user_commissions_api_v1_user_commissions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/withdrawals/balance\n  method: get\n  operationId: get_user_withdrawal_balance_api_v1_user_withdrawals_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/withdrawals/stripe-balance\n  method: get\n  operationId: get_user_stripe_balance_api_v1_user_withdrawals_stripe_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/withdrawals\n  method: get\n  operationId: list_user_withdrawals_api_v1_user_withdrawals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/withdrawals\n  method: post\n  operationId: create_user_withdrawal_api_v1_user_withdrawals_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/withdrawals/payout-account\n  method: get\n  operationId: get_user_payout_account_api_v1_user_withdrawals_payout_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/withdrawals/payout-account/onboarding-link\n\
  \  method: post\n  operationId: create_user_payout_account_onboarding_link_api_v1_user_withdrawals_payout_account_onboarding_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user/withdrawals/payout-account/login-link\n  method: post\n  operationId: create_user_payout_account_login_link_api_v1_user_withdrawals_payout_account_login_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/recommendations/search\n\
  \  method: post\n  operationId: search_recommendations_api_v1_recommendations_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recommendations/{offer_id}/resolve-link\n  method: post\n  operationId: resolve_offer_link_api_v1_recommendations__offer_id__resolve_link_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/recommend/product/search\n  method: post\n  operationId: search_products_api_v1_recommend_product_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shopping/search\n  method: post\n  operationId:\
  \ search_api_v1_shopping_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shopping/categories\n  method: get\n  operationId: categories_api_v1_shopping_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/travel/search\n  method: post\n  operationId: search_api_v1_travel_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/travel/categories\n  method: get\n  operationId: categories_api_v1_travel_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/travel/cities\n  method: get\n  operationId: cities_api_v1_travel_cities_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: post\n  operationId: create_event_api_v1_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events/click\n  method: post\n  operationId: report_click_api_v1_events_click_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events/search\n  method: post\n  operationId: search_api_v1_events_search_post\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/categories\n  method: get\n  operationId: categories_api_v1_events_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/affiliate-conversions\n  method: post\n  operationId: create_conversion_api_v1_affiliate_conversions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stripe/connect/webhook\n  method: post\n  operationId: handle_stripe_connect_webhook_api_v1_stripe_connect_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/click-records\n  method: get\n  operationId: list_click_records_platform_api_v1_click_records_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/withdrawals\n  method: get\n  operationId: list_withdrawals_platform_api_v1_withdrawals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/withdrawals/{withdrawal_id}/manual-paid\n  method: post\n  operationId: mark_withdrawal_paid_manually_platform_api_v1_withdrawals__withdrawal_id__manual_paid_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/click-callers\n  method: get\n  operationId: list_click_callers_platform_api_v1_click_callers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/advertisers\n  method: get\n  operationId: list_advertisers_platform_api_v1_advertisers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/advertisers/{advertiser_id}/block\n  method: post\n  operationId: block_advertiser_platform_api_v1_advertisers__advertiser_id__block_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/advertisers/{advertiser_id}/unblock\n  method: post\n  operationId: unblock_advertiser_platform_api_v1_advertisers__advertiser_id__unblock_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/advertisers/syncs/active\n  method: get\n  operationId: get_active_advertiser_sync_platform_api_v1_advertisers_syncs_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/advertisers/syncs\n  method: get\n  operationId: list_advertiser_syncs_platform_api_v1_advertisers_syncs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/cj/advertisers/sync\n  method: post\n  operationId: sync_cj_advertisers_platform_api_v1_cj_advertisers_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/partnerboost/advertisers/sync\n  method: post\n  operationId: sync_partnerboost_advertisers_platform_api_v1_partnerboost_advertisers_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /platform/api/v1/cj/commissions/by-click-id/{click_id}\n  method: get\n  operationId: get_cj_commissions_by_click_id_platform_api_v1_cj_commissions_by_click_id__click_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/cj/commissions/sync\n  method: post\n  operationId: sync_cj_commissions_platform_api_v1_cj_commissions_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/partnerboost/commissions/sync\n  method: post\n  operationId: sync_partnerboost_commissions_platform_api_v1_partnerboost_commissions_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/cj/product-feeds\n  method: get\n  operationId: list_cj_product_feeds_platform_api_v1_cj_product_feeds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/cj/product-feeds/imports/active\n  method: get\n  operationId: get_active_cj_product_feed_import_platform_api_v1_cj_product_feeds_imports_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/cj/product-feeds/imports\n  method: get\n  operationId: list_cj_product_feed_imports_platform_api_v1_cj_product_feeds_imports_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/cj/product-feeds/imports\n  method: post\n  operationId: start_cj_product_feed_import_platform_api_v1_cj_product_feeds_imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/cj/products/imports\n  method: post\n  operationId: start_cj_product_import_platform_api_v1_cj_products_imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/partnerboost/products/imports/active\n\
  \  method: get\n  operationId: get_active_partnerboost_product_import_platform_api_v1_partnerboost_products_imports_active_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/partnerboost/products/imports\n  method: get\n  operationId: list_partnerboost_product_imports_platform_api_v1_partnerboost_products_imports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/partnerboost/products/imports\n  method: post\n  operationId: start_partnerboost_product_import_platform_api_v1_partnerboost_products_imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /platform/api/v1/product-imports/{import_job_id}/fail\n  method: post\n  operationId: mark_product_import_failed_platform_api_v1_product_imports__import_job_id__fail_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/commission-share-config/global\n  method: get\n  operationId: get_global_commission_share_config_platform_api_v1_commission_share_config_global_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/commission-share-config/global\n  method: put\n  operationId: update_global_commission_share_config_platform_api_v1_commission_share_config_global_put\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /platform/api/v1/commission-share-config/users/{owner_user_id}\n  method: get\n  operationId: get_user_commission_share_config_platform_api_v1_commission_share_config_users__owner_user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform/api/v1/commission-share-config/users/{owner_user_id}\n  method: put\n  operationId: update_user_commission_share_config_platform_api_v1_commission_share_config_users__owner_user_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job/api/v1/cj/commissions/sync\n  method: post\n  operationId: sync_cj_commissions_job_api_v1_cj_commissions_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job/api/v1/partnerboost/commissions/sync\n  method: post\n  operationId: sync_partnerboost_commissions_job_api_v1_partnerboost_commissions_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/intentlink-io/agentic-access/intentlink-io-agentic-access.yml
summary_line: 64 operations · 27 acting
tags:
- AI Monetization
- Ad Networks
- Conversational AI
- MCP Protocol
- Skills
- Revenue Sharing
- Compliance
- Analytics
---
