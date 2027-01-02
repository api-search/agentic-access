---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 15
api_specs:
- filename: xdogtrading-com-admin-api-openapi.yml
  format: yaml
  label: xDog Trading Admin API
  slug: xdogtrading-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-admin-api-openapi.yml
- filename: xdogtrading-com-health-api-openapi.yml
  format: yaml
  label: xDog Trading Health API
  slug: xdogtrading-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-health-api-openapi.yml
- filename: xdogtrading-com-healthz-api-openapi.yml
  format: yaml
  label: xDog Trading Healthz API
  slug: xdogtrading-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-healthz-api-openapi.yml
- filename: xdogtrading-com-mcp-api-openapi.yml
  format: yaml
  label: xDog Trading MCP API
  slug: xdogtrading-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-mcp-api-openapi.yml
- filename: xdogtrading-com-oauth-api-openapi.yml
  format: yaml
  label: xDog Trading OAuth API
  slug: xdogtrading-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-oauth-api-openapi.yml
- filename: xdogtrading-com-tools-api-openapi.yml
  format: yaml
  label: xDog Trading Tools API
  slug: xdogtrading-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-tools-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: xDog Trading Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/cleanup-revoked
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke-tenant
operation_count: 27
overview: 'xDog Trading exposes 27 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 9 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: xDog Trading
provider_slug: xdogtrading-com
slug: xdogtrading-com-agentic-access
source_filename: xdogtrading-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xdogtrading-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 15\n    acting: 12\n  by_consequence:\n    read: 15\n    write: 9\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/\n\
  \  method: get\n  operationId: mcp_get_mcp__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/\n  method: post\n  operationId: mcp_proxy_mcp__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcp_get_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_proxy_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tenants\n  method: get\n  operationId: list_tenants_admin_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tenants\n  method: post\n  operationId: create_tenant_admin_tenants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys\n  method: get\n  operationId: list_keys_admin_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/keys\n  method: post\n  operationId: issue_key_admin_keys_post\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/tenants/{tenant_id}/admin\n  method: patch\n  operationId: set_tenant_admin_admin_tenants__tenant_id__admin_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/{key_id}\n  method: delete\n  operationId: revoke_key_admin_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/tenants/{tenant_id}/usage\n  method: get\n  operationId: tenant_usage_admin_tenants__tenant_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tools\n  method: get\n  operationId: list_tools_admin_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/cleanup-revoked\n  method: post\n  operationId: cleanup_revoked_admin_cleanup_revoked_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /admin/tenants/{tenant_id}\n  method: delete\n  operationId: remove_tenant_admin_tenants__tenant_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools\n  method: get\n  operationId: list_tools_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server/mcp\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: register_client_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorize\n  method: get\n  operationId: authorize_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/requests/{request_id}\n  method: get\n  operationId: get_request_oauth_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/approve\n  method: post\n  operationId: approve_oauth_approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke-tenant\n  method: post\n\
  \  operationId: revoke_tenant_oauth_revoke_tenant_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /token\n  method: post\n  operationId: token_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xdogtrading-com/agentic-access/xdogtrading-com-agentic-access.yml
summary_line: 27 operations · 12 acting · 3 human-in-the-loop
tags:
- Artificial Intelligence
- Trading
- Market Data
- Real-Time
- Tools
---
