---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 14
api_specs:
- filename: spendnod-com-activity-api-openapi.yml
  format: yaml
  label: SpendNod Activity API
  slug: spendnod-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-activity-api-openapi.yml
- filename: spendnod-com-agents-api-openapi.yml
  format: yaml
  label: SpendNod Agents API
  slug: spendnod-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-agents-api-openapi.yml
- filename: spendnod-com-authorization-api-openapi.yml
  format: yaml
  label: SpendNod Authorization API
  slug: spendnod-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-authorization-api-openapi.yml
- filename: spendnod-com-dashboard-api-openapi.yml
  format: yaml
  label: SpendNod Dashboard API
  slug: spendnod-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-dashboard-api-openapi.yml
- filename: spendnod-com-meta-api-openapi.yml
  format: yaml
  label: SpendNod Meta API
  slug: spendnod-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-meta-api-openapi.yml
- filename: spendnod-com-oauth-api-openapi.yml
  format: yaml
  label: SpendNod OAuth API
  slug: spendnod-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-oauth-api-openapi.yml
- filename: spendnod-com-requests-api-openapi.yml
  format: yaml
  label: SpendNod Requests API
  slug: spendnod-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-requests-api-openapi.yml
- filename: spendnod-com-rules-api-openapi.yml
  format: yaml
  label: SpendNod Rules API
  slug: spendnod-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-rules-api-openapi.yml
- filename: spendnod-com-usage-api-openapi.yml
  format: yaml
  label: SpendNod Usage API
  slug: spendnod-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spendnod-com/openapi/spendnod-com-usage-api-openapi.yml
consequence_counts:
  read: 14
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SpendNod Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/agents/{agent_id}
operation_count: 31
overview: 'SpendNod exposes 31 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 16 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SpendNod
provider_slug: spendnod-com
slug: spendnod-com-agentic-access
source_filename: spendnod-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/spendnod-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 17\n    connected: 14\n  by_consequence:\n    write: 16\n    read: 14\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/authorize\n  method: post\n  operationId: create_authorization_request_v1_authorize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/authorize/{request_id}\n  method: get\n  operationId:\
  \ get_authorization_request_v1_authorize__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/authorize/{request_id}\n  method: delete\n  operationId: cancel_authorization_request_v1_authorize__request_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: get\n  operationId: list_agents_v1_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: post\n  operationId: create_agent_v1_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: patch\n  operationId: update_agent_v1_agents__agent_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}\n  method: delete\n  operationId: revoke_agent_v1_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path:\
  \ /v1/rules/templates\n  method: get\n  operationId: list_rule_templates_v1_rules_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/rules\n  method: get\n  operationId: list_rules_v1_agents__agent_id__rules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/rules\n  method: post\n  operationId: create_rule_v1_agents__agent_id__rules_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}\n  method: patch\n  operationId: update_rule_v1_rules__rule_id__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rules/{rule_id}\n  method: delete\n  operationId: delete_rule_v1_rules__rule_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/rules/template\n  method: post\n  operationId: apply_template_v1_agents__agent_id__rules_template_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/rules/backup\n  method: get\n  operationId: get_rule_backup_v1_agents__agent_id__rules_backup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/rules/restore\n  method: post\n  operationId: restore_rules_v1_agents__agent_id__rules_restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: get\n  operationId: list_requests_v1_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests/{request_id}/approve\n  method:\
  \ post\n  operationId: approve_request_v1_requests__request_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{request_id}/deny\n  method: post\n  operationId: deny_request_v1_requests__request_id__deny_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboard/stats\n  method: get\n  operationId: get_stats_v1_dashboard_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboard/activity\n\
  \  method: get\n  operationId: get_activity_v1_dashboard_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity/export\n  method: get\n  operationId: export_activity_v1_activity_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauth_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method:\
  \ get\n  operationId: oauth_authorize_form_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/login\n  method: post\n  operationId: oauth_login_oauth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/consent\n  method: get\n  operationId: oauth_consent_form_oauth_consent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n  method: post\n  operationId: oauth_consent_submit_oauth_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/forgot-password\n  method: post\n  operationId: oauth_forgot_password_oauth_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: oauth_token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register\n  method: post\n  operationId: oauth_register_oauth_register_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/spendnod-com/agentic-access/spendnod-com-agentic-access.yml
summary_line: 31 operations · 17 acting · 1 human-in-the-loop
tags:
- Open Source
- Authorization
- Artificial Intelligence
- Gateways
- MCP
---
