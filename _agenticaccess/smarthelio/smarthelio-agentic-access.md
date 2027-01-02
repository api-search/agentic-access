---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: smarthelio-admin-api-openapi.yml
  format: yaml
  label: SmartHelio Admin API
  slug: smarthelio-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-admin-api-openapi.yml
- filename: smarthelio-getagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Get Agent Context API
  slug: smarthelio-getagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-getagentcontext-api-openapi.yml
- filename: smarthelio-health-api-openapi.yml
  format: yaml
  label: SmartHelio Health API
  slug: smarthelio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-health-api-openapi.yml
- filename: smarthelio-llm-chat-api-openapi.yml
  format: yaml
  label: SmartHelio Llm Chat API
  slug: smarthelio-llm-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-llm-chat-api-openapi.yml
- filename: smarthelio-threads-api-openapi.yml
  format: yaml
  label: SmartHelio Threads API
  slug: smarthelio-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-threads-api-openapi.yml
- filename: smarthelio-updateagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Update Agent Context API
  slug: smarthelio-updateagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-updateagentcontext-api-openapi.yml
- filename: smarthelio-usage-api-openapi.yml
  format: yaml
  label: SmartHelio Usage API
  slug: smarthelio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SmartHelio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'SmartHelio exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SmartHelio
provider_slug: smarthelio
slug: smarthelio-agentic-access
source_filename: smarthelio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/smarthelio-gaia-lens-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 8\n    acting: 6\n  by_consequence:\n    read: 8\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /getAgentContext\n  method: get\n  operationId: get_agent_context_getAgentContext_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /updateAgentContext\n  method: post\n  operationId: update_agent_context_updateAgentContext_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads\n  method: get\n  operationId: get_all_threads_endpoint_threads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{thread_id}/messages\n  method: get\n  operationId: get_thread_messages_endpoint_threads__thread_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/threads/list\n  method: post\n  operationId: post_admin_threads_list_admin_threads_list_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /admin/threads/messages\n  method: post\n  operationId: post_admin_thread_messages_admin_threads_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm-chat\n  method: post\n  operationId: llm_chat_llm_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage/users\n  method: post\n  operationId: list_distinct_users_usage_users_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /usage/user\n  method: post\n  operationId: list_usage_for_user_usage_user_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/messages\n  method: post\n  operationId: list_all_messages_usage_messages_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/users/recent\n  method: post\n  operationId: list_recent_users_usage_users_recent_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/verify\n  method: post\n  operationId: admin_verify_admin_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{username}/signup\n  method: post\n  operationId: sign_up_user_admin_users__username__signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/smarthelio/agentic-access/smarthelio-agentic-access.yml
summary_line: 14 operations · 6 acting
tags:
- Company
- Solar
- Energy
- Battery Storage
- Predictive Maintenance
- Artificial Intelligence
- Analytics
- Renewable Energy
---
