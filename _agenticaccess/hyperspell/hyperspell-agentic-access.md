---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 33
api_specs:
- filename: hyperspell-actions-api-openapi.yml
  format: yaml
  label: Hyperspell Actions API
  slug: hyperspell-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-actions-api-openapi.yml
- filename: hyperspell-authentication-api-openapi.yml
  format: yaml
  label: Hyperspell Authentication API
  slug: hyperspell-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-authentication-api-openapi.yml
- filename: hyperspell-connections-api-openapi.yml
  format: yaml
  label: Hyperspell Connections API
  slug: hyperspell-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-connections-api-openapi.yml
- filename: hyperspell-device-auth-api-openapi.yml
  format: yaml
  label: Hyperspell Device Auth API
  slug: hyperspell-device-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-device-auth-api-openapi.yml
- filename: hyperspell-emotional-state-api-openapi.yml
  format: yaml
  label: Hyperspell Emotional State API
  slug: hyperspell-emotional-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-emotional-state-api-openapi.yml
- filename: hyperspell-entities-api-openapi.yml
  format: yaml
  label: Hyperspell Entities API
  slug: hyperspell-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-entities-api-openapi.yml
- filename: hyperspell-evaluation-api-openapi.yml
  format: yaml
  label: Hyperspell Evaluation API
  slug: hyperspell-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-evaluation-api-openapi.yml
- filename: hyperspell-folder-policies-api-openapi.yml
  format: yaml
  label: Hyperspell Folder Policies API
  slug: hyperspell-folder-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folder-policies-api-openapi.yml
- filename: hyperspell-folders-api-openapi.yml
  format: yaml
  label: Hyperspell Folders API
  slug: hyperspell-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-folders-api-openapi.yml
- filename: hyperspell-integrations-api-openapi.yml
  format: yaml
  label: Hyperspell Integrations API
  slug: hyperspell-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-integrations-api-openapi.yml
- filename: hyperspell-live-api-openapi.yml
  format: yaml
  label: Hyperspell Live API
  slug: hyperspell-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-live-api-openapi.yml
- filename: hyperspell-memories-api-openapi.yml
  format: yaml
  label: Hyperspell Memories API
  slug: hyperspell-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-memories-api-openapi.yml
- filename: hyperspell-messages-api-openapi.yml
  format: yaml
  label: Hyperspell Messages API
  slug: hyperspell-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-messages-api-openapi.yml
- filename: hyperspell-oauth-api-openapi.yml
  format: yaml
  label: Hyperspell OAuth API
  slug: hyperspell-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-oauth-api-openapi.yml
- filename: hyperspell-traces-api-openapi.yml
  format: yaml
  label: Hyperspell Traces API
  slug: hyperspell-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-traces-api-openapi.yml
- filename: hyperspell-users-api-openapi.yml
  format: yaml
  label: Hyperspell Users API
  slug: hyperspell-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-users-api-openapi.yml
- filename: hyperspell-vault-api-openapi.yml
  format: yaml
  label: Hyperspell Vault API
  slug: hyperspell-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperspell/openapi/hyperspell-vault-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  safety-critical: 1
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Hyperspell Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /connections/{connection_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /actions/send_message
operation_count: 68
overview: 'Hyperspell exposes 68 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 33 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hyperspell
provider_slug: hyperspell
slug: hyperspell-agentic-access
source_filename: hyperspell-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/hyperspell-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    acting: 35\n    connected: 33\n  by_consequence:\n    write: 33\n    read: 33\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /memories/conditional/add\n  method: post\n  operationId: add_conditional_memories_conditional_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/add\n  method: post\n\
  \  operationId: add_memories_add_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/add/bulk\n  method: post\n  operationId: add_bulk_memories_add_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/conditional/update/{resource_id}\n  method: post\n  operationId: update_conditional_memories_conditional_update__resource_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/update/{source}/{resource_id}\n  method: post\n  operationId: update_memories_update__source___resource_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/upload\n  method: post\n  operationId: upload_memories_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/sharing/requests\n  method: get\n  operationId: list_sharing_requests_memories_sharing_requests_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/sharing/decide\n  method: post\n  operationId: decide_sharing_request_memories_sharing_decide_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/activity/history\n  method: get\n  operationId: list_activity_history_memories_activity_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/activity/checkpoints/{checkpoint_id}\n  method: get\n  operationId: get_activity_checkpoint_memories_activity_checkpoints__checkpoint_id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/activity/checkpoints/{checkpoint_id}/sharing\n  method: post\n  operationId: request_activity_checkpoint_sharing_memories_activity_checkpoints__checkpoint_id__sharing_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: post\n  operationId: post_messages_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trace/add\n  method: post\n  operationId: add_trace_trace_add_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/query\n  method: post\n  operationId: query_memories_memories_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/list\n  method: get\n  operationId: list_memories_memories_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/status\n  method: get\n  operationId: get_indexing_status_memories_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /memories/get/{source}/{resource_id}\n  method: get\n  operationId: get_memory_memories_get__source___resource_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/delete/{source}/{resource_id}\n  method: delete\n  operationId: delete_memory_memories_delete__source___resource_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/approve/{source}/{resource_id}\n  method: post\n  operationId: approve_memory_memories_approve__source___resource_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/reject/{source}/{resource_id}\n  method: post\n  operationId: reject_memory_memories_reject__source___resource_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live/sources\n  method: get\n  operationId: list_live_sources_live_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{source}/resources\n  method: get\n  operationId: list_live_resources_live__source__resources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /live/{source}/resources/{resource_id}\n  method: get\n  operationId: fetch_live_resource_live__source__resources__resource_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{source}/search\n  method: post\n  operationId: search_live_source_live__source__search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evaluate/query/{query_id}\n  method: post\n  operationId: create_feedback_evaluate_query__query_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluate/query/{query_id}\n  method: get\n  operationId: get_query_evaluate_query__query_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evaluate/highlight/{highlight_id}\n  method: post\n  operationId: create_chunk_feedback_evaluate_highlight__highlight_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluate/queries\n  method: get\n  operationId: list_queries_evaluate_queries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/user_token\n  method: post\n  operationId: generate_user_token_auth_user_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: user_info_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/delete\n  method: delete\n  operationId: delete_user_auth_delete_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: list_users_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/device-login\n  method:\
  \ post\n  operationId: device_login_auth_device_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/device-poll\n  method: post\n  operationId: device_poll_auth_device_poll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/list\n  method: get\n  operationId: list_integrations_integrations_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/{integration_id}/connect\n\
  \  method: get\n  operationId: connect_integration_integrations__integration_id__connect_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/{integration_id}/connections/{connection_id}/permissions\n  method: post\n  operationId: update_connection_permissions_integrations__integration_id__connections__connection_id__permissions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/{integration_id}/channels\n  method: get\n  operationId: list_channels_integrations__integration_id__channels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /integrations/{integration_id}/connections/{connection_id}\n  method: patch\n  operationId: update_connection_options_integrations__integration_id__connections__connection_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/websites\n  method: get\n  operationId: list_websites_integrations_web_crawler_websites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/web_crawler/websites/pages\n  method: get\n  operationId: website_pages_integrations_web_crawler_websites_pages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /integrations/web_crawler/schedule\n  method: get\n  operationId: website_schedule_integrations_web_crawler_schedule_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/web_crawler/schedule\n  method: put\n  operationId: set_website_schedule_integrations_web_crawler_schedule_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/crawl/refresh\n  method: post\n  operationId: refresh_website_integrations_web_crawler_crawl_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/crawl\n  method: post\n  operationId: index_website_integrations_web_crawler_crawl_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/crawl/status\n  method: get\n  operationId: website_crawl_progress_integrations_web_crawler_crawl_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/web_crawler/crawl/cancel\n  method: post\n  operationId: cancel_website_crawl_integrations_web_crawler_crawl_cancel_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/websites/remove\n  method: post\n  operationId: remove_website_integrations_web_crawler_websites_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/web_crawler/index\n  method: get\n  operationId: crawl_website_integrations_web_crawler_index_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/web_crawler/status\n  method: get\n  operationId:\
  \ crawl_status_integrations_web_crawler_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/list\n  method: get\n  operationId: list_connections_connections_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connection_id}/revoke\n  method: delete\n  operationId: revoke_connection_connections__connection_id__revoke_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /connections/{connection_id}/folder-policies\n  method: get\n  operationId: list_connection_policies_connections__connection_id__folder_policies_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connection_id}/folder-policies\n  method: post\n  operationId: create_connection_policy_connections__connection_id__folder_policies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connection_id}/folder-policies\n  method: put\n  operationId: batch_update_connection_policies_connections__connection_id__folder_policies_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /connections/{connection_id}/folder-policies/{policy_id}\n  method: delete\n  operationId: delete_connection_policy_connections__connection_id__folder_policies__policy_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connection_id}/folders\n  method: get\n  operationId: list_folders_connections__connection_id__folders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token-exchange/issue\n  method: post\n  operationId: issue_oauth_token_exchange_oauth_token_exchange_issue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vault/list\n  method: get\n  operationId: list_vaults_vault_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emotional-state\n  method: get\n  operationId: get_latest_emotional_state_emotional_state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emotional-state\n  method: post\n  operationId: store_emotional_state_emotional_state_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /emotional-state\n  method: delete\n  operationId: delete_emotional_state_emotional_state_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emotional-state/recent\n  method: get\n  operationId: get_recent_emotional_states_emotional_state_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: get\n  operationId: list_entities_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{entity_id}\n  method: get\n  operationId: get_entity_entities__entity_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/search\n  method: post\n  operationId: search_entities_entities_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions/send_message\n  method: post\n  operationId: send_message_actions_send_message_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /actions/add_reaction\n  method: post\n  operationId: add_reaction_actions_add_reaction_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hyperspell/agentic-access/hyperspell-agentic-access.yml
summary_line: 68 operations · 35 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Memory
- Retrieval
- Search
- Knowledge Management
- MCP
- Agents
---
