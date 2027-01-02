---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: realping-tw-account-api-openapi.yml
  format: yaml
  label: RealPing Account API
  slug: realping-tw-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-account-api-openapi.yml
- filename: realping-tw-address-api-openapi.yml
  format: yaml
  label: RealPing Address API
  slug: realping-tw-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-address-api-openapi.yml
- filename: realping-tw-area-stats-api-openapi.yml
  format: yaml
  label: RealPing Area Stats API
  slug: realping-tw-area-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-area-stats-api-openapi.yml
- filename: realping-tw-billing-api-openapi.yml
  format: yaml
  label: RealPing Billing API
  slug: realping-tw-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-billing-api-openapi.yml
- filename: realping-tw-building-api-openapi.yml
  format: yaml
  label: RealPing Building API
  slug: realping-tw-building-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-building-api-openapi.yml
- filename: realping-tw-comps-estimate-api-openapi.yml
  format: yaml
  label: RealPing Comps Estimate API
  slug: realping-tw-comps-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-comps-estimate-api-openapi.yml
- filename: realping-tw-health-api-openapi.yml
  format: yaml
  label: RealPing Health API
  slug: realping-tw-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-health-api-openapi.yml
- filename: realping-tw-listings-api-openapi.yml
  format: yaml
  label: RealPing Listings API
  slug: realping-tw-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-listings-api-openapi.yml
- filename: realping-tw-parking-api-openapi.yml
  format: yaml
  label: RealPing Parking API
  slug: realping-tw-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-parking-api-openapi.yml
- filename: realping-tw-rent-yield-api-openapi.yml
  format: yaml
  label: RealPing Rent Yield API
  slug: realping-tw-rent-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-rent-yield-api-openapi.yml
- filename: realping-tw-signup-api-openapi.yml
  format: yaml
  label: RealPing Signup API
  slug: realping-tw-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-signup-api-openapi.yml
- filename: realping-tw-transactions-api-openapi.yml
  format: yaml
  label: RealPing Transactions API
  slug: realping-tw-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-transactions-api-openapi.yml
- filename: realping-tw-usage-api-openapi.yml
  format: yaml
  label: RealPing Usage API
  slug: realping-tw-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-usage-api-openapi.yml
- filename: realping-tw-value-check-api-openapi.yml
  format: yaml
  label: RealPing Value Check API
  slug: realping-tw-value-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realping-tw/openapi/realping-tw-value-check-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: RealPing Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /account/keys/{key_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 19
overview: 'RealPing exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RealPing
provider_slug: realping-tw
slug: realping-tw-agentic-access
source_filename: realping-tw-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/realping-tw-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 13\n    acting: 6\n  by_consequence:\n    read: 13\n    write: 4\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signup\n  method: post\n  operationId: signup_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/keys\n  method: post\n  operationId: account_create_key_account_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/keys\n  method: get\n  operationId: account_list_keys_account_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/keys/{key_id}/revoke\n  method: post\n  operationId: account_revoke_key_account_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /account/subscription\n  method: get\n  operationId: account_subscription_account_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/ecpay/notify\n  method: post\n  operationId: billing_ecpay_notify_billing_ecpay_notify_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/ecpay/period\n  method: post\n  operationId: billing_ecpay_period_billing_ecpay_period_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: usage_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method: get\n  operationId: transactions_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings\n  method: get\n  operationId: listings_listings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /area-stats\n  method: get\n  operationId: area_stats_area_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address\n  method: get\n  operationId: address_address_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /building\n  method: get\n  operationId: building_building_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parking\n  method: get\n  operationId: parking_parking_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rent-yield\n  method: get\n  operationId: rent_yield_rent_yield_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps-estimate\n  method: get\n  operationId: comps_estimate_comps_estimate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /value-check\n  method: get\n  operationId: value_check_value_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/realping-tw/agentic-access/realping-tw-agentic-access.yml
summary_line: 19 operations · 6 acting · 1 human-in-the-loop
tags:
- Real Estate
- Data
- Taiwan
- Open Data
---
