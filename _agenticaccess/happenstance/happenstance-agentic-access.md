---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 12
api_specs:
- filename: happenstance-chat-api-openapi.yml
  format: yaml
  label: Happenstance Chat API
  slug: happenstance-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-chat-api-openapi.yml
- filename: happenstance-groups-api-openapi.yml
  format: yaml
  label: Happenstance Groups API
  slug: happenstance-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-groups-api-openapi.yml
- filename: happenstance-health-api-openapi.yml
  format: yaml
  label: Happenstance Health API
  slug: happenstance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-health-api-openapi.yml
- filename: happenstance-livez-api-openapi.yml
  format: yaml
  label: Happenstance Livez API
  slug: happenstance-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-livez-api-openapi.yml
- filename: happenstance-research-api-openapi.yml
  format: yaml
  label: Happenstance Research API
  slug: happenstance-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-research-api-openapi.yml
- filename: happenstance-search-api-openapi.yml
  format: yaml
  label: Happenstance Search API
  slug: happenstance-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-search-api-openapi.yml
- filename: happenstance-usage-api-openapi.yml
  format: yaml
  label: Happenstance Usage API
  slug: happenstance-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-usage-api-openapi.yml
- filename: happenstance-users-api-openapi.yml
  format: yaml
  label: Happenstance Users API
  slug: happenstance-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-users-api-openapi.yml
- filename: happenstance-validate-key-api-openapi.yml
  format: yaml
  label: Happenstance Validate Key API
  slug: happenstance-validate-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happenstance/openapi/happenstance-validate-key-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Happenstance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/chat/{chat_id}/messages
operation_count: 17
overview: 'Happenstance exposes 17 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Happenstance
provider_slug: happenstance
slug: happenstance-agentic-access
source_filename: happenstance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/happenstance-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 5\n    connected: 12\n  by_consequence:\n    write: 4\n    read: 12\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search\n  method: post\n  operationId: create_search_v1_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/{search_id}\n  method: get\n  operationId: get_search_v1_search__search_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/{search_id}/find-more\n  method: post\n  operationId: find_more_search_v1_search__search_id__find_more_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research\n  method: post\n  operationId: create_research_v1_research_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/{research_id}\n  method: get\n  operationId: get_research_v1_research__research_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/users/me\n  method: get\n  operationId: get_current_user_profile_v1_users_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: get\n  operationId: get_groups_v1_groups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}\n  method: get\n  operationId: get_group_v1_groups__group_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat\n  method: post\n  operationId:\
  \ create_chat_v1_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: get\n  operationId: list_chats_v1_chat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/{chat_id}\n  method: get\n  operationId: get_chat_v1_chat__chat_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/{chat_id}/messages\n  method: post\n  operationId: send_chat_message_v1_chat__chat_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/{chat_id}/turns/{turn_id}\n  method: get\n  operationId: get_chat_turn_v1_chat__chat_id__turns__turn_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/{chat_id}/turns/{turn_id}/cancel\n  method: post\n  operationId: cancel_chat_turn_v1_chat__chat_id__turns__turn_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/{chat_id}/people\n  method: get\n  operationId: get_chat_people_v1_chat__chat_id__people_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/{chat_id}/drafts\n  method: get\n  operationId: get_chat_drafts_v1_chat__chat_id__drafts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/happenstance/agentic-access/happenstance-agentic-access.yml
summary_line: 17 operations · 5 acting
tags:
- Company
- People Search
- Artificial Intelligence
- Networking
- Warm Introductions
- Sales
- Recruiting
- MCP
- Y Combinator
---
