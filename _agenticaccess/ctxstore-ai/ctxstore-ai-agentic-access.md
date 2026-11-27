---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 13
api_specs:
- filename: ctxstore-ai-account-api-openapi.yml
  format: yaml
  label: ctxstore.ai Account API
  slug: ctxstore-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-account-api-openapi.yml
- filename: ctxstore-ai-admin-api-openapi.yml
  format: yaml
  label: ctxstore.ai Admin API
  slug: ctxstore-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-admin-api-openapi.yml
- filename: ctxstore-ai-context-api-openapi.yml
  format: yaml
  label: ctxstore.ai Context API
  slug: ctxstore-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-context-api-openapi.yml
- filename: ctxstore-ai-events-api-openapi.yml
  format: yaml
  label: ctxstore.ai Events API
  slug: ctxstore-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-events-api-openapi.yml
- filename: ctxstore-ai-facts-api-openapi.yml
  format: yaml
  label: ctxstore.ai Facts API
  slug: ctxstore-ai-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-facts-api-openapi.yml
- filename: ctxstore-ai-openapi-json-api-openapi.yml
  format: yaml
  label: ctxstore.ai Openapi.json API
  slug: ctxstore-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-openapi-json-api-openapi.yml
- filename: ctxstore-ai-search-api-openapi.yml
  format: yaml
  label: ctxstore.ai Search API
  slug: ctxstore-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-search-api-openapi.yml
- filename: ctxstore-ai-stats-api-openapi.yml
  format: yaml
  label: ctxstore.ai Stats API
  slug: ctxstore-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-stats-api-openapi.yml
- filename: ctxstore-ai-users-api-openapi.yml
  format: yaml
  label: ctxstore.ai Users API
  slug: ctxstore-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-users-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ctxstore.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/account/invites/{grant_id}
operation_count: 19
overview: 'ctxstore.ai exposes 19 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ctxstore.ai
provider_slug: ctxstore-ai
slug: ctxstore-ai-agentic-access
source_filename: ctxstore-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/ctxstore-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 6\n    connected: 13\n  by_consequence:\n    write: 5\n    read: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/facts\n  method: post\n  operationId: store_fact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/context\n  method: get\n  operationId: get_context\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/facts/search\n  method: post\n  operationId: search_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: post\n  operationId: search_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/facts/{fact_id}\n  method: get\n  operationId: get_fact_by_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/facts/{fact_id}\n  method: delete\n  operationId: delete_fact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: watch_events_sse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: get_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/metrics\n  method: get\n  operationId: get_admin_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/admin/tenants\n  method: get\n  operationId: get_admin_tenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/admin/gift-days\n  method: post\n  operationId: post_admin_gift_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/me\n  method: get\n  operationId: get_users_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/audit\n  method: get\n  operationId: list_audit_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/audit/export\n  method: get\n  operationId: export_audit_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: get_openapi_spec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/invites\n  method: post\n  operationId: create_namespace_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/invites\n  method: get\n  operationId: list_namespace_grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/invites/{grant_id}/accept\n  method: post\n  operationId: accept_namespace_invite\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/invites/{grant_id}\n  method: delete\n  operationId: revoke_namespace_grant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ctxstore-ai/agentic-access/ctxstore-ai-agentic-access.yml
summary_line: 19 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Memory
- MCP
- Context Management
- Developer Tools
---
