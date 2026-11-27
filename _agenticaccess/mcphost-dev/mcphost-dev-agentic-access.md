---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 49
api_specs:
- filename: mcphost-dev-assets-api-openapi.yml
  format: yaml
  label: mcphost Assets API
  slug: mcphost-dev-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-assets-api-openapi.yml
- filename: mcphost-dev-billing-api-openapi.yml
  format: yaml
  label: mcphost Billing API
  slug: mcphost-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-billing-api-openapi.yml
- filename: mcphost-dev-claim-api-openapi.yml
  format: yaml
  label: mcphost Claim API
  slug: mcphost-dev-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-claim-api-openapi.yml
- filename: mcphost-dev-help-api-openapi.yml
  format: yaml
  label: mcphost Help API
  slug: mcphost-dev-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-help-api-openapi.yml
- filename: mcphost-dev-oauth-api-openapi.yml
  format: yaml
  label: mcphost OAuth API
  slug: mcphost-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-oauth-api-openapi.yml
- filename: mcphost-dev-onboarding-api-openapi.yml
  format: yaml
  label: mcphost Onboarding API
  slug: mcphost-dev-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-onboarding-api-openapi.yml
- filename: mcphost-dev-public-tool-api-openapi.yml
  format: yaml
  label: mcphost Public Tool API
  slug: mcphost-dev-public-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-public-tool-api-openapi.yml
- filename: mcphost-dev-status-api-openapi.yml
  format: yaml
  label: mcphost Status API
  slug: mcphost-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-status-api-openapi.yml
- filename: mcphost-dev-webhooks-api-openapi.yml
  format: yaml
  label: mcphost Webhooks API
  slug: mcphost-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-webhooks-api-openapi.yml
- filename: mcphost-dev-well-known-api-openapi.yml
  format: yaml
  label: mcphost Well Known API
  slug: mcphost-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcphost-dev/openapi/mcphost-dev-well-known-api-openapi.yml
consequence_counts:
  read: 49
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: mcphost Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
operation_count: 63
overview: 'mcphost exposes 63 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mcphost
provider_slug: mcphost-dev
slug: mcphost-dev-agentic-access
source_filename: mcphost-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mcphost-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 49\n    acting: 14\n  by_consequence:\n    read: 49\n    write: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /.well-known/jwks.json\n  method: get\n  operationId: get__well_known_jwks_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/catalog.json\n  method: get\n  operationId: get__well_known_mcp_catalog_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/{namespace}/server.json\n  method: get\n  operationId: get__well_known_mcp_namespace_server_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: get__well_known_oauth_authorization_server\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server/t/{namespace}/mcp\n  method: get\n  operationId: get__well_known_oauth_authorization_server_t_namespace_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: get__well_known_oauth_protected_resource\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/login/mcp\n  method: get\n  operationId: get__well_known_oauth_protected_resource_login_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/t/{namespace}/mcp\n  method: get\n  operationId: get__well_known_oauth_protected_resource_t_namespace_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration\n  method: get\n  operationId: get__well_known_openid_configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openid-configuration/t/{namespace}/mcp\n\
  \  method: get\n  operationId: get__well_known_openid_configuration_t_namespace_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a/{id}\n  method: get\n  operationId: get_a_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a/{id}\n  method: post\n  operationId: post_a_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/cancel\n  method: get\n  operationId: get_billing_cancel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/done\n\
  \  method: get\n  operationId: get_billing_done\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/webhook\n  method: post\n  operationId: post_billing_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blobs/{id}\n  method: get\n  operationId: get_blobs_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities.json\n  method: get\n  operationId: get_capabilities_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/{id}\n\
  \  method: get\n  operationId: get_charts_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/github/callback\n  method: get\n  operationId: get_claim_github_callback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/methods.json\n  method: get\n  operationId: get_claim_methods_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/verify/{code}\n  method: get\n  operationId: get_claim_verify_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/{token}\n  method: get\n  operationId: get_claim_token\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/{token}\n  method: post\n  operationId: post_claim_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect\n  method: get\n  operationId: get_connect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/go/{client}\n  method: get\n  operationId: get_connect_go_client\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/callback/{provider}\n  method: get\n  operationId: get_connections_callback_provider\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/go/{token}\n  method: get\n  operationId: get_connections_go_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contract.json\n  method: get\n  operationId: get_contract_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{namespace}/{tool}\n  method: get\n  operationId: get_d_namespace_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: get_docs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /email/inbound/{namespace}\n  method: post\n  operationId: post_email_inbound_namespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /errors.json\n  method: get\n  operationId: get_errors_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events.json\n  method: get\n  operationId: get_events_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{run_id}\n  method: get\n  operationId: get_exports_run_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /f/{token}/{tool}\n  method: get\n  operationId: get_f_token_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /f/{token}/{tool}\n  method: post\n  operationId: post_f_token_tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: get_healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /help\n  method: get\n  operationId: get_help\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /help/{code}\n  method: get\n  operationId: get_help_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hook/{id}\n  method: post\n  operationId: post_hook_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hooks/{namespace}/{tool}\n  method: post\n  operationId: post_hooks_namespace_tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents.json\n  method: get\n  operationId: get_incidents_json\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: get_oauth_authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  operationId: post_oauth_authorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/federation/callback\n  method: get\n  operationId: get_oauth_federation_callback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/federation/callback\n\
  \  method: post\n  operationId: post_oauth_federation_callback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register\n  method: post\n  operationId: post_oauth_register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: post_oauth_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: post_oauth_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/unverified-app\n  method: get\n  operationId: get_oauth_unverified_app\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: get_openapi_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plans.json\n  method: get\n  operationId: get_plans_json\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /protocol/frames.json\n  method: get\n  operationId: get_protocol_frames_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reach\n  method: get\n  operationId: get_reach\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: get_status_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/new\n  method: get\n  operationId: get_u_new\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/new\n  method: post\n  operationId: post_u_new\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vault/callback\n  method: get\n  operationId: get_vault_callback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault/connect/{token}\n  method: get\n  operationId: get_vault_connect_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/{token}/{tool}\n  method: get\n  operationId: get_x_token_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/{token}/{tool}\n  method: options\n\
  \  operationId: options_x_token_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/{token}/{tool}\n  method: post\n  operationId: post_x_token_tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x/{token}/{tool}/runs/{run_id}\n  method: get\n  operationId: get_x_token_tool_runs_run_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mcphost-dev/agentic-access/mcphost-dev-agentic-access.yml
summary_line: 63 operations · 14 acting · 1 human-in-the-loop
tags:
- Hosting
- MCP
- Tools
- Platform
---
