---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 27
api_specs:
- filename: beyond-pricing-accounts-api-openapi.yml
  format: yaml
  label: Beyond Pricing Accounts API
  slug: beyond-pricing-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-accounts-api-openapi.yml
- filename: beyond-pricing-compsets-api-openapi.yml
  format: yaml
  label: Beyond Pricing Compsets API
  slug: beyond-pricing-compsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-compsets-api-openapi.yml
- filename: beyond-pricing-customizations-api-openapi.yml
  format: yaml
  label: Beyond Pricing Customizations API
  slug: beyond-pricing-customizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-customizations-api-openapi.yml
- filename: beyond-pricing-insights-api-openapi.yml
  format: yaml
  label: Beyond Pricing Insights API
  slug: beyond-pricing-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-insights-api-openapi.yml
- filename: beyond-pricing-listings-api-openapi.yml
  format: yaml
  label: Beyond Pricing Listings API
  slug: beyond-pricing-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-listings-api-openapi.yml
- filename: beyond-pricing-users-api-openapi.yml
  format: yaml
  label: Beyond Pricing Users API
  slug: beyond-pricing-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-users-api-openapi.yml
- filename: beyond-pricing-webhooks-api-openapi.yml
  format: yaml
  label: Beyond Pricing Webhooks API
  slug: beyond-pricing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-webhooks-api-openapi.yml
- filename: beyond-pricing-oauth2-api-openapi.yml
  format: yaml
  label: Beyond Pricing O Auth2 API
  slug: beyond-pricing-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-oauth2-api-openapi.yml
- filename: beyond-pricing-reservations-api-openapi.yml
  format: yaml
  label: Beyond Pricing Reservations API
  slug: beyond-pricing-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-pricing/openapi/beyond-pricing-reservations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 27
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Beyond Pricing Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/listings/{listing_id}/customizations/manual-overrides/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/listings/{listing_id}/customizations/checkin-checkout-days/
operation_count: 45
overview: 'Beyond Pricing exposes 45 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 16 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Beyond Pricing
provider_slug: beyond-pricing
slug: beyond-pricing-agentic-access
source_filename: beyond-pricing-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/beyond-pricing-accounts-api-openapi.yml, openapi/beyond-pricing-compsets-api-openapi.yml,\n  openapi/beyond-pricing-customizations-api-openapi.yml, openapi/beyond-pricing-insights-api-openapi.yml,\n  openapi/beyond-pricing-listings-api-openapi.yml, openapi/beyond-pricing-oauth2-api-openapi.yml,\n  openapi/beyond-pricing-reservations-api-openapi.yml, openapi/beyond-pricing-users-api-openapi.yml,\n  openapi/beyond-pricing-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 27\n    acting: 18\n  by_consequence:\n    read: 27\n    write: 16\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n\
  - path: /api/v1/users/{user_id}/accounts/\n  method: get\n  operationId: list_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - user:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{user_id}/accounts/\n  method: post\n  operationId: create_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - user:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/accounts/{account_id}/\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - user:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{user_id}/accounts/{account_id}/\n  method:\
  \ delete\n  operationId: delete_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - user:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/accounts/{account_id}/refresh/\n  method: post\n  operationId: refresh_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - user:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/compsets/\n  method: get\n  operationId: list_compsets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - compsets:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/compsets/{compset_id}/\n  method: get\n  operationId: get_compset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - compsets:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/\n  method: get\n  operationId: get_listing_all_customizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beyond:read\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/base-price/\n  method: get\n  operationId: get_listing_base_price_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/base-price/\n  method: patch\n  operationId:\
  \ patch_listing_base_price_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/checkin-checkout-days/\n  method: get\n  operationId: get_listing_checkin_checkout_days_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/checkin-checkout-days/\n  method: patch\n  operationId: patch_listing_checkin_checkout_days_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/extra-guest-fees/\n  method: get\n  operationId: get_listing_extra_guest_fee_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/extra-guest-fees/\n  method: patch\n  operationId: patch_listing_extra_guest_fee_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/listings/{listing_id}/customizations/gap-price-adjustments/\n  method: get\n  operationId: get_listing_gap_price_adjustments_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/gap-price-adjustments/\n  method: patch\n  operationId: patch_listing_gap_price_adjustments_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/manual-overrides/\n  method: get\n  operationId: get_listing_manual_overrides_customization\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/manual-overrides/\n  method: patch\n  operationId: patch_listing_manual_overrides_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/min-max-prices/\n  method: get\n  operationId: get_listing_min_max_prices_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/min-max-prices/\n\
  \  method: patch\n  operationId: patch_listing_min_max_prices_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/min-stays/\n  method: get\n  operationId: get_listing_min_stays_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/min-stays/\n  method: patch\n  operationId: patch_listing_min_stays_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/occupancy-based-pricing/\n  method: get\n  operationId: get_listing_occupancy_based_pricing_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/occupancy-based-pricing/\n  method: patch\n  operationId: patch_listing_occupancy_based_pricing_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/customizations/time-based-adjustments/\n\
  \  method: get\n  operationId: get_listing_time_based_adjustments_customization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/customizations/time-based-adjustments/\n  method: patch\n  operationId: patch_listing_time_based_adjustments_customization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/market-insights/\n  method: get\n  operationId: get_listing_market_insights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beyond:read\n    - insights:read\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/\n  method: get\n  operationId: list_listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beyond:read\n    - beyond:write\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/\n  method: get\n  operationId: get_listing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beyond:read\n    - beyond:write\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/activation/\n  method: patch\n  operationId: patch_listing_activation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{listing_id}/calendar/\n  method: get\n  operationId: list_listing_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - beyond:read\n    - reservations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/change-history/\n  method: get\n  operationId: list_listing_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/recommendations/\n  method: get\n  operationId: list_listing_recommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - listings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{listing_id}/refresh/\n  method:\
  \ post\n  operationId: refresh_listing_reservations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - listings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/token/\n  method: post\n  operationId: create_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reservations/\n  method: get\n  operationId: list_reservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reservations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/\n  method:\
  \ get\n  operationId: list_users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - user:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/\n  method: post\n  operationId: create_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - user:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/\n  method: get\n  operationId: get_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - user:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{user_id}/\n  method: delete\n  operationId: delete_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - user:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{user_id}/credentials/\n  method: get\n  operationId: list_user_credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - user:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-configuration/\n  method: get\n  operationId: get_webhook_configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-configuration/\n  method: patch\n  operationId: patch_webhook_configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook-events/\n  method: get\n  operationId: list_webhook_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook-events/{msg_id}/\n  method: get\n  operationId: get_webhook_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/beyond-pricing/agentic-access/beyond-pricing-agentic-access.yml
summary_line: 45 operations · 18 acting · 1 human-in-the-loop
tags:
- Company
- Short-Term Rental
- Vacation Rentals
- Revenue Management
- Dynamic Pricing
- Hospitality
- Property Management
- Travel
- Pricing
- JSON:API
---
