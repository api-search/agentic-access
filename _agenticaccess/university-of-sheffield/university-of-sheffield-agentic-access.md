---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 30
api_specs:
- filename: university-of-sheffield-admin-api-openapi.yml
  format: yaml
  label: University of Sheffield Admin API
  slug: university-of-sheffield-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-admin-api-openapi.yml
- filename: university-of-sheffield-api-auth-api-openapi.yml
  format: yaml
  label: University of Sheffield API Auth API
  slug: university-of-sheffield-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-api-auth-api-openapi.yml
- filename: university-of-sheffield-auth-api-openapi.yml
  format: yaml
  label: University of Sheffield Auth API
  slug: university-of-sheffield-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-auth-api-openapi.yml
- filename: university-of-sheffield-health-api-openapi.yml
  format: yaml
  label: University of Sheffield Health API
  slug: university-of-sheffield-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-health-api-openapi.yml
- filename: university-of-sheffield-metrics-api-openapi.yml
  format: yaml
  label: University of Sheffield Metrics API
  slug: university-of-sheffield-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-metrics-api-openapi.yml
- filename: university-of-sheffield-pvforecast-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvforecast API
  slug: university-of-sheffield-pvforecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvforecast-api-openapi.yml
- filename: university-of-sheffield-pvlive-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvlive API
  slug: university-of-sheffield-pvlive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvlive-api-openapi.yml
- filename: university-of-sheffield-pvlive-eu-api-openapi.yml
  format: yaml
  label: University of Sheffield Pvlive Eu API
  slug: university-of-sheffield-pvlive-eu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-pvlive-eu-api-openapi.yml
- filename: university-of-sheffield-user-api-openapi.yml
  format: yaml
  label: University of Sheffield User API
  slug: university-of-sheffield-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-user-api-openapi.yml
- filename: university-of-sheffield-users-api-openapi.yml
  format: yaml
  label: University of Sheffield Users API
  slug: university-of-sheffield-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-sheffield/openapi/university-of-sheffield-users-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 3
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: University of Sheffield Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/forgot-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/reset-password
operation_count: 51
overview: 'University of Sheffield exposes 51 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 18 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Sheffield
provider_slug: university-of-sheffield
slug: university-of-sheffield-agentic-access
source_filename: university-of-sheffield-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-sheffield-admin-api-openapi.yml, openapi/university-of-sheffield-api-auth-api-openapi.yml,\n  openapi/university-of-sheffield-auth-api-openapi.yml, openapi/university-of-sheffield-health-api-openapi.yml,\n  openapi/university-of-sheffield-metrics-api-openapi.yml, openapi/university-of-sheffield-pvforecast-api-openapi.yml,\n  openapi/university-of-sheffield-pvlive-api-openapi.yml, openapi/university-of-sheffield-pvlive-eu-api-openapi.yml,\n  openapi/university-of-sheffield-user-api-openapi.yml, openapi/university-of-sheffield-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 30\n    acting: 21\n  by_consequence:\n\
  \    read: 30\n    write: 18\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /admin/admin_page/{sort_col}/{direction}\n  method: get\n  operationId: admin_page_admin_admin_page__sort_col___direction__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/admin_page/\n  method: get\n  operationId: admin_page_admin_admin_page__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/admin_form/{user_id}\n  method: get\n  operationId: admin_user_form_admin_admin_form__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/admin_page/region/{user_id}\n  method: post\n  operationId: submit_region_admin_admin_page_region__user_id__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/admin_page/token/{user_id}\n  method: post\n  operationId: submit_token_admin_admin_page_token__user_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/admin_page/token_gen/{user_id}\n  method: post\n  operationId: submit_token_gen_admin_admin_page_token_gen__user_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/admin_page/user/{user_id}\n  method: post\n  operationId: submit_user_admin_admin_page_user__user_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/jwt/login\n  method: post\n  operationId: auth_jwt_login_auth_jwt_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/jwt/logout\n  method: post\n  operationId: auth_jwt_logout_auth_jwt_logout_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/jwt/register\n  method: post\n  operationId: register_register_auth_jwt_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/forgot-password\n  method: post\n  operationId: reset_forgot_password_auth_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /auth/reset-password\n  method: post\n  operationId: reset_reset_password_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/request-verify-token\n  method: post\n  operationId: verify_request_token_auth_request_verify_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: post\n  operationId: verify_verify_auth_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/cookie/login\n  method: post\n  operationId: auth_cookie_login_auth_cookie_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/cookie/logout\n  method: post\n  operationId: auth_cookie_logout_auth_cookie_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health/live\n  method:\
  \ get\n  operationId: liveness_probe_health_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: readiness_probe_health_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/hicast\n  method: get\n  operationId: hicast_pvforecast_api_v4_hicast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/gsp/{gsp_id}\n  method: get\n  operationId: pvforecast_gsp_pvforecast_api_v4_gsp__gsp_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/pes/0\n  method: get\n  operationId: pvforecast_pes0_pvforecast_api_v4_pes_0_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/pes/{pes_id}\n  method: get\n  operationId: pvforecast_pes_pvforecast_api_v4_pes__pes_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/forecast_bases_list\n  method: get\n  operationId: forecast_bases_list0_pvforecast_api_v4_forecast_bases_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvforecast/api/v4/forecast_bases_list/{gsp_id}\n\
  \  method: get\n  operationId: forecast_bases_list_pvforecast_api_v4_forecast_bases_list__gsp_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/gsp/{gsp_id}\n  method: get\n  operationId: pvlive_gsp_pvlive_api_v4_gsp__gsp_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/pes/0\n  method: get\n  operationId: pvlive_pes0_pvlive_api_v4_pes_0_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/pes/{pes_id}\n  method: get\n  operationId: pvlive_pes_pvlive_api_v4_pes__pes_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /pvlive/api/v4/gsp_list\n  method: get\n  operationId: pvlive_gsp_list_pvlive_api_v4_gsp_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/pes_list\n  method: get\n  operationId: pvlive_pes_list_pvlive_api_v4_pes_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/passiv_reading_count/{start_at}\n  method: get\n  operationId: passiv_reading_count_pvlive_api_v4_passiv_reading_count__start_at__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive/api/v4/peakgeneration\n  method: get\n  operationId: peakgeneration_pvlive_api_v4_peakgeneration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive_eu/api/v5/nuts_list\n  method: get\n  operationId: pvlive_eu_nuts_list_pvlive_eu_api_v5_nuts_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pvlive_eu/api/v5/nuts/{nuts_code}\n  method: get\n  operationId: pvlive_eu_nuts_pvlive_eu_api_v5_nuts__nuts_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/login\n  method: get\n  operationId: get_login_form_user_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/login\n  method: post\n  operationId: handle_login_user_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/register\n  method: post\n  operationId: handle_registration_user_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/register\n  method: get\n  operationId: get_register_form_user_register_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/logout\n  method: get\n  operationId: handle_logout_user_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /user/user\n  method: get\n  operationId: pvforecast_user_user_user_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/forgot-password\n  method: get\n  operationId: forgot_password_page_user_forgot_password_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/forgot-password\n  method: post\n  operationId: handle_forgot_password_user_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/reset-password\n  method: get\n  operationId: reset_password_page_user_reset_password_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/reset-password\n  method: post\n  operationId: handle_reset_password_submission_user_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /user/verify\n  method: get\n  operationId: verify_page_user_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/verify\n  method: post\n  operationId: handle_verify_user_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  operationId: users_current_user_users_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me\n  method: patch\n  operationId: users_patch_current_user_users_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: get\n  operationId: users_user_users__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /users/{id}\n  method: patch\n  operationId: users_patch_user_users__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: delete\n  operationId: users_delete_user_users__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/university-of-sheffield/agentic-access/university-of-sheffield-agentic-access.yml
summary_line: 51 operations · 21 acting · 3 human-in-the-loop
tags:
- University
- Higher Education
- Education
- United Kingdom
- Russell Group
- Research Data
- Open Access
- OAI-PMH
- Identity Federation
- Solar Energy
- Energy Data
- Research Computing
---
