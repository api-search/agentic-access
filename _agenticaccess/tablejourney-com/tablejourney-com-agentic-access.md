---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 18
api_specs:
- filename: tablejourney-com-a2a-api-openapi.yml
  format: yaml
  label: TableJourney A2a API
  slug: tablejourney-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-a2a-api-openapi.yml
- filename: tablejourney-com-bookable-api-openapi.yml
  format: yaml
  label: TableJourney Bookable API
  slug: tablejourney-com-bookable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-bookable-api-openapi.yml
- filename: tablejourney-com-festivals-api-openapi.yml
  format: yaml
  label: TableJourney Festivals API
  slug: tablejourney-com-festivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-festivals-api-openapi.yml
- filename: tablejourney-com-meta-api-openapi.yml
  format: yaml
  label: TableJourney Meta API
  slug: tablejourney-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-meta-api-openapi.yml
- filename: tablejourney-com-oauth-api-openapi.yml
  format: yaml
  label: TableJourney OAuth API
  slug: tablejourney-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-oauth-api-openapi.yml
- filename: tablejourney-com-partners-api-openapi.yml
  format: yaml
  label: TableJourney Partners API
  slug: tablejourney-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-partners-api-openapi.yml
- filename: tablejourney-com-places-api-openapi.yml
  format: yaml
  label: TableJourney Places API
  slug: tablejourney-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-places-api-openapi.yml
- filename: tablejourney-com-site-api-openapi.yml
  format: yaml
  label: TableJourney Site API
  slug: tablejourney-com-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tablejourney-com/openapi/tablejourney-com-site-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  safety-critical: 2
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: TableJourney Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/oauth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/partners/password/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/partners/payout-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/partners/payout-method/confirm
operation_count: 36
overview: 'TableJourney exposes 36 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 14 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TableJourney
provider_slug: tablejourney-com
slug: tablejourney-com-agentic-access
source_filename: tablejourney-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tablejourney-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 18\n    acting: 18\n  by_consequence:\n    read: 18\n    write: 14\n    safety-critical: 2\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  operationId: cities_api_v1_cities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/places\n  method: get\n  operationId: places_api_v1_places_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plan/{country}/{city}\n  method: get\n  operationId: plan_api_v1_plan__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places/{country}/{city}/{kind}/{slug}\n  method: get\n  operationId: place_api_v1_places__country___city___kind___slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/festivals\n  method: get\n  operationId: festivals_api_v1_festivals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences\n  method: get\n  operationId: experiences_api_v1_experiences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stays/{country}/{city}\n  method: get\n  operationId: stays_api_v1_stays__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cars/{country}/{city}\n  method: get\n  operationId: cars_api_v1_cars__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tickets/{country}/{city}\n  method: get\n  operationId: tickets_api_v1_tickets__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/things-to-do/{country}/{city}\n  method: get\n  operationId: things_to_do_rest_api_v1_things_to_do__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dishes\n  method: get\n  operationId: dishes_api_v1_dishes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/itineraries/{country}/{city}\n  method: get\n  operationId: itineraries_api_v1_itineraries__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/expand/search\n  method: get\n  operationId: expand_search_api_expand_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partners/email\n  method: post\n  operationId: partner_add_email_api_v1_partners_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/signup\n  method: post\n  operationId: partner_signup_api_v1_partners_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/verify\n  method: post\n  operationId: partner_verify_api_v1_partners_verify_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/login\n  method: post\n  operationId: partner_login_api_v1_partners_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/login-code\n  method: post\n  operationId: partner_login_code_api_v1_partners_login_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/partners/login-code/verify\n  method: post\n  operationId: partner_login_code_verify_api_v1_partners_login_code_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/logout\n  method: post\n  operationId: partner_logout_api_v1_partners_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/password/forgot\n  method: post\n  operationId: partner_password_forgot_api_v1_partners_password_forgot_post\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/password/reset\n  method: post\n  operationId: partner_password_reset_api_v1_partners_password_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/partners/password/change\n  method: post\n  operationId: partner_password_change_api_v1_partners_password_change_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/me\n  method: get\n  operationId: partner_me_api_v1_partners_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partners/settings\n  method: post\n  operationId: partner_settings_update_api_v1_partners_settings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/api-key\n  method: post\n  operationId: partner_api_key_api_v1_partners_api_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/payout-method\n  method: post\n  operationId: partner_payout_method_api_v1_partners_payout_method_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partners/payout-method/confirm\n  method: post\n  operationId: partner_payout_confirm_api_v1_partners_payout_method_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/partners/link\n  method: get\n  operationId: partner_link_api_v1_partners_link_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partners/stats\n  method: get\n  operationId: partner_stats_api_v1_partners_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/register\n  method: post\n  operationId: oauth_register_api_v1_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth/authorize\n  method: get\n  operationId: oauth_authorize_api_v1_oauth_authorize_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth/token\n  method: post\n  operationId: oauth_token_api_v1_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth/revoke\n  method: post\n  operationId: oauth_revoke_api_v1_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/a2a\n  method: post\n  operationId: a2a_rpc_api_v1_a2a_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tablejourney-com/agentic-access/tablejourney-com-agentic-access.yml
summary_line: 36 operations · 18 acting · 2 human-in-the-loop
tags:
- Food Guides
- Travel
- Food Tours
- Cooking Classes
- Festivals
- Hotels
- Restaurants
- Booking
---
