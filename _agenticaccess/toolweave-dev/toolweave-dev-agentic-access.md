---
acting_count: 91
action_class_counts:
  acting: 91
  connected: 61
api_specs:
- filename: toolweave-dev-admin-api-openapi.yml
  format: yaml
  label: toolweave Admin API
  slug: toolweave-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-admin-api-openapi.yml
- filename: toolweave-dev-approvals-api-openapi.yml
  format: yaml
  label: toolweave Approvals API
  slug: toolweave-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-approvals-api-openapi.yml
- filename: toolweave-dev-auth-api-openapi.yml
  format: yaml
  label: toolweave Auth API
  slug: toolweave-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-auth-api-openapi.yml
- filename: toolweave-dev-authorize-api-openapi.yml
  format: yaml
  label: toolweave Authorize API
  slug: toolweave-dev-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-authorize-api-openapi.yml
- filename: toolweave-dev-blog-api-openapi.yml
  format: yaml
  label: toolweave Blog API
  slug: toolweave-dev-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-blog-api-openapi.yml
- filename: toolweave-dev-dashboard-api-openapi.yml
  format: yaml
  label: toolweave Dashboard API
  slug: toolweave-dev-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-dashboard-api-openapi.yml
- filename: toolweave-dev-docs-api-openapi.yml
  format: yaml
  label: toolweave Docs API
  slug: toolweave-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-docs-api-openapi.yml
- filename: toolweave-dev-en-api-openapi.yml
  format: yaml
  label: toolweave En API
  slug: toolweave-dev-en-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-en-api-openapi.yml
- filename: toolweave-dev-files-api-openapi.yml
  format: yaml
  label: toolweave Files API
  slug: toolweave-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-files-api-openapi.yml
- filename: toolweave-dev-health-api-openapi.yml
  format: yaml
  label: toolweave Health API
  slug: toolweave-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-health-api-openapi.yml
- filename: toolweave-dev-hooks-api-openapi.yml
  format: yaml
  label: toolweave Hooks API
  slug: toolweave-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-hooks-api-openapi.yml
- filename: toolweave-dev-info-api-openapi.yml
  format: yaml
  label: toolweave Info API
  slug: toolweave-dev-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-info-api-openapi.yml
- filename: toolweave-dev-join-api-openapi.yml
  format: yaml
  label: toolweave Join API
  slug: toolweave-dev-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-join-api-openapi.yml
- filename: toolweave-dev-login-api-openapi.yml
  format: yaml
  label: toolweave Login API
  slug: toolweave-dev-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-login-api-openapi.yml
- filename: toolweave-dev-me-api-openapi.yml
  format: yaml
  label: toolweave Me API
  slug: toolweave-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-me-api-openapi.yml
- filename: toolweave-dev-media-api-openapi.yml
  format: yaml
  label: toolweave Media API
  slug: toolweave-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-media-api-openapi.yml
- filename: toolweave-dev-register-api-openapi.yml
  format: yaml
  label: toolweave Register API
  slug: toolweave-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-register-api-openapi.yml
- filename: toolweave-dev-token-api-openapi.yml
  format: yaml
  label: toolweave Token API
  slug: toolweave-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-token-api-openapi.yml
- filename: toolweave-dev-toolweave-api-openapi.yml
  format: yaml
  label: toolweave Toolweave API
  slug: toolweave-dev-toolweave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-toolweave-api-openapi.yml
- filename: toolweave-dev-well-known-api-openapi.yml
  format: yaml
  label: toolweave .well Known API
  slug: toolweave-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolweave-dev/openapi/toolweave-dev-well-known-api-openapi.yml
consequence_counts:
  read: 61
  safety-critical: 4
  write: 87
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: toolweave Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/tokens/{token_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/connectors/{connector_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/fleet/{name}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dashboard/tokens/{token_id}/revoke
operation_count: 152
overview: 'toolweave exposes 152 API operations that an AI agent could call, of which 91 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 61 read, 87 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: toolweave
provider_slug: toolweave-dev
slug: toolweave-dev-agentic-access
source_filename: toolweave-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/toolweave-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 152\n  by_action_class:\n    connected: 61\n    acting: 91\n  by_consequence:\n    read: 61\n    write: 87\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /dashboard\n  method: get\n  operationId: dashboard_home_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/analytics\n  method: get\n  operationId: analytics_page_dashboard_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /dashboard/tokens\n  method: get\n  operationId: tokens_page_dashboard_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/tokens/create\n  method: post\n  operationId: tokens_create_dashboard_tokens_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/tokens/{token_id}/revoke\n  method: post\n  operationId: tokens_revoke_dashboard_tokens__token_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n \
  \     proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/keys\n  method: get\n  operationId: keys_page_dashboard_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/keys/save\n  method: post\n  operationId: keys_save_dashboard_keys_save_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/keys/{provider}/delete\n  method: post\n  operationId: keys_delete_dashboard_keys__provider__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/keys/{provider}/test\n  method: post\n  operationId: keys_test_dashboard_keys__provider__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/keys/{provider}/test-inline\n  method: post\n  operationId: keys_test_inline_dashboard_keys__provider__test_inline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/lang/{lang}\n  method: get\n  operationId: switch_language_dashboard_lang__lang__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin\n  method: get\n  operationId: admin_home_admin_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/analytics\n  method: get\n  operationId: admin_analytics_admin_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users\n  method: get\n  operationId: admin_users_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/{user_id}/status\n  method: post\n  operationId: admin_user_status_admin_users__user_id__status_post\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/budget\n  method: post\n  operationId: admin_user_budget_admin_users__user_id__budget_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/token_budget\n  method: post\n  operationId: admin_user_token_budget_admin_users__user_id__token_budget_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /admin/users/{user_id}/connector_limit\n  method: post\n  operationId: admin_user_connector_limit_admin_users__user_id__connector_limit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/discovery_limit\n  method: post\n  operationId: admin_user_discovery_limit_admin_users__user_id__discovery_limit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/browser_session_limit\n  method: post\n  operationId: admin_user_browser_session_limit_admin_users__user_id__browser_session_limit_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/package\n  method: post\n  operationId: admin_user_package_admin_users__user_id__package_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{user_id}/delete\n  method: post\n  operationId: admin_user_delete_admin_users__user_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invites\n  method: get\n  operationId: admin_invites_admin_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/invites/create\n  method: post\n  operationId: admin_invites_create_admin_invites_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invites/{code}/delete\n  method: post\n  operationId: admin_invites_delete_admin_invites__code__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tokens\n  method: get\n  operationId: admin_tokens_admin_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tokens/{token_id}/revoke\n  method: post\n  operationId: admin_tokens_revoke_admin_tokens__token_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/packages\n  method: get\n  operationId: admin_packages_list_admin_packages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /admin/packages/create\n  method: post\n  operationId: admin_packages_create_admin_packages_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/packages/{package_id}/edit\n  method: get\n  operationId: admin_package_edit_admin_packages__package_id__edit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/packages/{package_id}/meta\n  method: post\n  operationId: admin_package_update_meta_admin_packages__package_id__meta_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/packages/{package_id}/provider\n  method: post\n  operationId: admin_package_set_provider_admin_packages__package_id__provider_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/packages/{package_id}/default\n  method: post\n  operationId: admin_package_set_default_admin_packages__package_id__default_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/packages/{package_id}/delete\n  method: post\n  operationId:\
  \ admin_package_delete_admin_packages__package_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /docs/{slug}.md\n  method: get\n  operationId: get_doc_raw_docs__slug__md_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/{slug}\n  method: get\n  operationId: get_doc_html_docs__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/connectors\n  method: get\n  operationId: connectors_list_dashboard_connectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/connectors/new\n  method: get\n  operationId: connectors_new_form_dashboard_connectors_new_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/connectors/discover-start\n  method: post\n  operationId: discover_start_dashboard_connectors_discover_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/discover-stream/{job_id}\n  method: get\n  operationId: discover_stream_dashboard_connectors_discover_stream__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /dashboard/connectors/discover-status/{job_id}\n  method: get\n  operationId: discover_status_dashboard_connectors_discover_status__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/connectors/discover-finalize/{job_id}\n  method: post\n  operationId: discover_finalize_dashboard_connectors_discover_finalize__job_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/discover\n  method: post\n  operationId: connectors_discover_dashboard_connectors_discover_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/save\n  method: post\n  operationId: connectors_save_dashboard_connectors_save_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/{connector_id}\n  method: get\n  operationId: connector_detail_dashboard_connectors__connector_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/connectors/{connector_id}/key\n  method: post\n  operationId: connector_set_key_dashboard_connectors__connector_id__key_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/{connector_id}/activate\n  method: post\n  operationId: connector_activate_dashboard_connectors__connector_id__activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/{connector_id}/disable\n  method: post\n  operationId: connector_disable_dashboard_connectors__connector_id__disable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/connectors/{connector_id}/delete\n  method: post\n  operationId: connector_delete_dashboard_connectors__connector_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/connectors/{connector_id}/meta\n  method: post\n  operationId: connector_update_meta_dashboard_connectors__connector_id__meta_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /dashboard/connectors/{connector_id}/test\n  method: post\n  operationId: connector_test_dashboard_connectors__connector_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents\n  method: get\n  operationId: agents_list_dashboard_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/agents/new\n  method: get\n  operationId: agents_new_form_dashboard_agents_new_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/agents/create\n  method: post\n  operationId: agents_create_dashboard_agents_create_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}\n  method: get\n  operationId: agent_detail_dashboard_agents__agent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/agents/{agent_id}/edit\n  method: get\n  operationId: agent_edit_form_dashboard_agents__agent_id__edit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/agents/{agent_id}/update\n  method: post\n  operationId: agent_update_dashboard_agents__agent_id__update_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}/toggle\n  method: post\n  operationId: agent_toggle_dashboard_agents__agent_id__toggle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}/regenerate-webhook\n  method: post\n  operationId: agent_regenerate_webhook_dashboard_agents__agent_id__regenerate_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}/run\n  method: post\n  operationId: agent_run_now_dashboard_agents__agent_id__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}/delete\n  method: post\n  operationId: agent_delete_dashboard_agents__agent_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/agents/{agent_id}/runs/{run_id}\n  method: get\n  operationId: run_detail_dashboard_agents__agent_id__runs__run_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/agents/{agent_id}/artifacts/{artifact_id}\n  method: get\n  operationId: artifact_detail_dashboard_agents__agent_id__artifacts__artifact_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/mailbox\n  method: get\n  operationId: mailbox_page_dashboard_mailbox_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/mailbox/save\n  method: post\n  operationId: mailbox_save_dashboard_mailbox_save_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/mailbox/delete\n  method: post\n  operationId: mailbox_delete_dashboard_mailbox_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/mailbox/test\n  method: post\n  operationId: mailbox_test_dashboard_mailbox_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/templates\n  method: get\n  operationId: templates_list_dashboard_templates_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/templates/new\n  method: get\n  operationId: templates_new_dashboard_templates_new_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/templates/create\n  method: post\n  operationId: templates_create_dashboard_templates_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/templates/{template_id}\n  method: get\n  operationId: templates_edit_dashboard_templates__template_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /dashboard/templates/{template_id}/update\n  method: post\n  operationId: templates_update_dashboard_templates__template_id__update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/templates/{template_id}/delete\n  method: post\n  operationId: templates_delete_dashboard_templates__template_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team\n  method: get\n  operationId: team_list_dashboard_team_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/team/name\n  method: post\n  operationId: team_name_save_dashboard_team_name_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/new\n  method: get\n  operationId: team_new_form_dashboard_team_new_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/team/create\n  method: post\n  operationId: team_create_dashboard_team_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}\n  method: get\n  operationId: team_member_card_dashboard_team__member_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/team/{member_id}/edit\n  method: get\n  operationId: team_edit_form_dashboard_team__member_id__edit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/team/{member_id}/update\n  method: post\n  operationId: team_update_dashboard_team__member_id__update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /dashboard/team/{member_id}/toggle\n  method: post\n  operationId: team_toggle_dashboard_team__member_id__toggle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/delete\n  method: post\n  operationId: team_delete_dashboard_team__member_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/engine\n  method: post\n  operationId: team_engine_save_dashboard_team__member_id__engine_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/avatar/generate\n  method: post\n  operationId: team_avatar_generate_dashboard_team__member_id__avatar_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/avatar/upload\n  method: post\n  operationId: team_avatar_upload_dashboard_team__member_id__avatar_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/voice\n  method: post\n  operationId: team_voice_save_dashboard_team__member_id__voice_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/voice/preview\n  method: post\n  operationId: team_voice_preview_dashboard_team__member_id__voice_preview_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/voice/agent\n  method: post\n  operationId:\
  \ team_voice_agent_save_dashboard_team__member_id__voice_agent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/calls/number/add\n  method: post\n  operationId: team_call_number_add_dashboard_team__member_id__calls_number_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/calls/number/{number_id}/delete\n  method: post\n  operationId: team_call_number_delete_dashboard_team__member_id__calls_number__number_id__delete_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/calls/allow/add\n  method: post\n  operationId: team_call_allow_add_dashboard_team__member_id__calls_allow_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/calls/allow/{allow_id}/delete\n  method: post\n  operationId: team_call_allow_delete_dashboard_team__member_id__calls_allow__allow_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/team/{member_id}/calls/allow/{allow_id}/consent\n  method: post\n  operationId: team_call_allow_consent_dashboard_team__member_id__calls_allow__allow_id__consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (49 KB total) ---\n# Full source: https://artifacts.apis.io/toolweave-dev/agentic-access/toolweave-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/toolweave-dev/agentic-access/toolweave-dev-agentic-access.yml
summary_line: 152 operations · 91 acting · 4 human-in-the-loop
tags:
- MCP Gateway
- AI teammates
- no-code connectors
---
