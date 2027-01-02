---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 24
api_specs:
- filename: stremai-com-admin-api-openapi.yml
  format: yaml
  label: StremAI Admin API
  slug: stremai-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-admin-api-openapi.yml
- filename: stremai-com-auth-api-openapi.yml
  format: yaml
  label: StremAI Auth API
  slug: stremai-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-auth-api-openapi.yml
- filename: stremai-com-dashboard-api-openapi.yml
  format: yaml
  label: StremAI Dashboard API
  slug: stremai-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-dashboard-api-openapi.yml
- filename: stremai-com-health-api-openapi.yml
  format: yaml
  label: StremAI Health API
  slug: stremai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-health-api-openapi.yml
- filename: stremai-com-models-api-openapi.yml
  format: yaml
  label: StremAI Models API
  slug: stremai-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-models-api-openapi.yml
- filename: stremai-com-strem-ai-api-openapi.yml
  format: yaml
  label: StremAI Strem AI API
  slug: stremai-com-strem-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-strem-ai-api-openapi.yml
- filename: stremai-com-tenants-api-openapi.yml
  format: yaml
  label: StremAI Tenants API
  slug: stremai-com-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-tenants-api-openapi.yml
- filename: stremai-com-waitlist-api-openapi.yml
  format: yaml
  label: StremAI Waitlist API
  slug: stremai-com-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-waitlist-api-openapi.yml
- filename: stremai-com-chat-completions-api-openapi.yml
  format: yaml
  label: StremAI Chat Completions API
  slug: stremai-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stremai-com/openapi/stremai-com-chat-completions-api-openapi.yml
consequence_counts:
  read: 24
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: StremAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/dashboard/keys/{key_id}
operation_count: 40
overview: 'StremAI exposes 40 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StremAI
provider_slug: stremai-com
slug: stremai-com-agentic-access
source_filename: stremai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stremai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    acting: 16\n    connected: 24\n  by_consequence:\n    write: 15\n    read: 24\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: chat_completions_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}\n  method: get\n  operationId: get_model_v1_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: readiness_health_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/signup\n  method: post\n  operationId: signup_api_auth_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: get_me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/invites\n  method: get\n  operationId: list_invites_api_auth_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/auth/invites\n  method: post\n  operationId: create_invite_api_auth_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dashboard/stats\n  method: get\n  operationId: get_stats_api_dashboard_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/keys\n  method: get\n  operationId: list_api_keys_api_dashboard_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/keys\n  method: post\n  operationId: create_api_key_api_dashboard_keys_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dashboard/keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_api_dashboard_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/dashboard/requests\n  method: get\n  operationId: get_recent_requests_api_dashboard_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard/savings\n  method: get\n  operationId: get_savings_breakdown_api_dashboard_savings_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tenants\n  method: get\n  operationId: list_tenants_api_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tenants\n  method: post\n  operationId: create_tenant_api_tenants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tenants/{tenant_id}/stats\n  method: get\n  operationId: get_tenant_stats_api_tenants__tenant_id__stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/admin/model-versions\n  method: get\n  operationId: list_model_versions_api_admin_model_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/model-versions\n  method: post\n  operationId: create_model_version_api_admin_model_versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/model-versions/{version_id}/evaluate\n  method: post\n  operationId: evaluate_version_api_admin_model_versions__version_id__evaluate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/model-versions/{version_id}/promote\n  method: post\n  operationId: promote_version_endpoint_api_admin_model_versions__version_id__promote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/agent-traces\n  method: get\n  operationId: list_agent_traces_api_admin_agent_traces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agent-traces/{trace_id}\n  method: get\n  operationId: get_agent_trace_api_admin_agent_traces__trace_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/agent-insights\n  method: get\n  operationId: get_agent_insights_api_admin_agent_insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/dashboard/agent-traces\n  method: get\n  operationId: list_tenant_agent_traces_api_admin_dashboard_agent_traces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/training/eligible-clusters\n  method: get\n  operationId: list_eligible_clusters_api_admin_training_eligible_clusters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/training/trigger\n  method: post\n  operationId: trigger_training_endpoint_api_admin_training_trigger_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/training/jobs\n  method: get\n  operationId: list_training_jobs_api_admin_training_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/micro-models\n  method: get\n  operationId: list_micro_models_api_admin_micro_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/micro-models/{model_id}/promote\n  method: post\n  operationId: promote_micro_model_api_admin_micro_models__model_id__promote_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/micro-models/{model_id}/retire\n  method: post\n  operationId: retire_micro_model_api_admin_micro_models__model_id__retire_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/micro-models/{model_id}/rollback\n  method: post\n  operationId: rollback_micro_model_api_admin_micro_models__model_id__rollback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/waitlist\n  method: get\n  operationId: list_waitlist_api_admin_waitlist_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/waitlist/{entry_id}/invite\n  method: post\n  operationId: mark_waitlist_invited_api_admin_waitlist__entry_id__invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/platform-stats\n  method: get\n  operationId: get_platform_stats_api_admin_platform_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/admin/revenue\n  method: get\n  operationId: get_revenue_analytics_api_admin_revenue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/waitlist\n  method: post\n  operationId: join_waitlist_api_waitlist_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stremai-com/agentic-access/stremai-com-agentic-access.yml
summary_line: 40 operations · 16 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Memory
- Collaboration
- Developer Tools
---
