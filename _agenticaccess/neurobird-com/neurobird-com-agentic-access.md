---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 26
api_specs:
- filename: neurobird-com-admin-api-openapi.yml
  format: yaml
  label: Neurobird Admin API
  slug: neurobird-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-admin-api-openapi.yml
- filename: neurobird-com-analyze-api-openapi.yml
  format: yaml
  label: Neurobird Analyze API
  slug: neurobird-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-analyze-api-openapi.yml
- filename: neurobird-com-aurora-api-openapi.yml
  format: yaml
  label: Neurobird Aurora API
  slug: neurobird-com-aurora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-aurora-api-openapi.yml
- filename: neurobird-com-auth-api-openapi.yml
  format: yaml
  label: Neurobird Auth API
  slug: neurobird-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-auth-api-openapi.yml
- filename: neurobird-com-billing-api-openapi.yml
  format: yaml
  label: Neurobird Billing API
  slug: neurobird-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-billing-api-openapi.yml
- filename: neurobird-com-contact-api-openapi.yml
  format: yaml
  label: Neurobird Contact API
  slug: neurobird-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-contact-api-openapi.yml
- filename: neurobird-com-dashboard-api-openapi.yml
  format: yaml
  label: Neurobird Dashboard API
  slug: neurobird-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-dashboard-api-openapi.yml
- filename: neurobird-com-dashboard-html-api-openapi.yml
  format: yaml
  label: Neurobird Dashboard.html API
  slug: neurobird-com-dashboard-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-dashboard-html-api-openapi.yml
- filename: neurobird-com-download-api-openapi.yml
  format: yaml
  label: Neurobird Download API
  slug: neurobird-com-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-download-api-openapi.yml
- filename: neurobird-com-files-preview-api-openapi.yml
  format: yaml
  label: Neurobird Files Preview API
  slug: neurobird-com-files-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-files-preview-api-openapi.yml
- filename: neurobird-com-generate-files-api-openapi.yml
  format: yaml
  label: Neurobird Generate Files API
  slug: neurobird-com-generate-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-generate-files-api-openapi.yml
- filename: neurobird-com-guest-usage-api-openapi.yml
  format: yaml
  label: Neurobird Guest Usage API
  slug: neurobird-com-guest-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-guest-usage-api-openapi.yml
- filename: neurobird-com-result-api-openapi.yml
  format: yaml
  label: Neurobird Result API
  slug: neurobird-com-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-result-api-openapi.yml
- filename: neurobird-com-screenshot-api-openapi.yml
  format: yaml
  label: Neurobird Screenshot API
  slug: neurobird-com-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-screenshot-api-openapi.yml
- filename: neurobird-com-stats-api-openapi.yml
  format: yaml
  label: Neurobird Stats API
  slug: neurobird-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-stats-api-openapi.yml
- filename: neurobird-com-status-api-openapi.yml
  format: yaml
  label: Neurobird Status API
  slug: neurobird-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neurobird-com/openapi/neurobird-com-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 26
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Neurobird Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/reset-password
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
operation_count: 42
overview: 'Neurobird exposes 42 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 14 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neurobird
provider_slug: neurobird-com
slug: neurobird-com-agentic-access
source_filename: neurobird-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/geo-neurobird-openapi.json, openapi/neurobird-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    acting: 16\n    connected: 26\n  by_consequence:\n    write: 14\n    read: 26\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/auth/jwt/login\n  method: post\n  operationId: auth_jwt_login_api_auth_jwt_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/jwt/logout\n\
  \  method: post\n  operationId: auth_jwt_logout_api_auth_jwt_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/users/me\n  method: get\n  operationId: users_current_user_api_auth_users_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/users/me\n  method: patch\n  operationId: users_patch_current_user_api_auth_users_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/users/{id}\n\
  \  method: get\n  operationId: users_user_api_auth_users__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/users/{id}\n  method: patch\n  operationId: users_patch_user_api_auth_users__id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/users/{id}\n  method: delete\n  operationId: users_delete_user_api_auth_users__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/register\n\
  \  method: post\n  operationId: register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/forgot-password\n  method: post\n  operationId: forgot_password_api_auth_forgot_password_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/reset-password\n  method: post\n  operationId: reset_password_api_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/admin/stats\n  method: get\n  operationId: admin_stats_api_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/analyses\n  method: get\n  operationId: admin_analyses_api_admin_analyses_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users\n  method: get\n  operationId: admin_users_api_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/downloads\n  method: get\n  operationId: admin_downloads_api_admin_downloads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/me\n  method: get\n  operationId: dashboard_me_api_dashboard_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/analyses\n  method: get\n  operationId: dashboard_analyses_api_dashboard_analyses_get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/stats\n  method: get\n  operationId: dashboard_stats_api_dashboard_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout\n  method: post\n  operationId: create_checkout_api_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal\n  method: post\n  operationId: create_portal_api_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/subscription\n  method: get\n  operationId: subscription_status_api_billing_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/webhook\n  method: post\n  operationId: stripe_webhook_api_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analyze/stream\n  method: get\n  operationId: analyze_stream_api_analyze_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analyze/reconnect\n  method: get\n  operationId: analyze_reconnect_api_analyze_reconnect_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: public_stats_api_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guest-usage\n  method: get\n  operationId: guest_usage_api_guest_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contact\n  method: post\n  operationId: post_contact_api_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/status\n  method: get\n  operationId: get_status_api_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/result\n  method: get\n  operationId: get_result_api_result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/result/slug/{slug}\n  method: get\n  operationId: get_result_by_slug_api_result_slug__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/download\n  method: get\n  operationId: download_files_api_download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/files-preview\n  method: get\n  operationId: files_preview_api_files_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generate-files\n  method: get\n  operationId: generate_files_stream_api_generate_files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/screenshot\n  method: get\n  operationId: get_screenshot_api_screenshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard\n  method: get\n  operationId: serve_dashboard_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /dashboard.html\n  method: get\n  operationId: serve_dashboard_html_dashboard_html_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aurora\n  method: get\n  operationId: serve_aurora_aurora_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/aurora/login\n  method: post\n  operationId: aurora_login_api_aurora_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat\n  method: post\n  operationId: chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead\n  method: post\n  operationId: lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/neurobird-com/agentic-access/neurobird-com-agentic-access.yml
summary_line: 42 operations · 16 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Agency
- Product Studio
- Machine Learning
- Automation
- Consulting
---
