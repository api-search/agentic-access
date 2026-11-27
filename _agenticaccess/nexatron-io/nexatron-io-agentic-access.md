---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 16
api_specs:
- filename: nexatron-io-auth-api-openapi.yml
  format: yaml
  label: Nexatron Auth API
  slug: nexatron-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-auth-api-openapi.yml
- filename: nexatron-io-connections-api-openapi.yml
  format: yaml
  label: Nexatron Connections API
  slug: nexatron-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-connections-api-openapi.yml
- filename: nexatron-io-contact-api-openapi.yml
  format: yaml
  label: Nexatron Contact API
  slug: nexatron-io-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-contact-api-openapi.yml
- filename: nexatron-io-conversations-api-openapi.yml
  format: yaml
  label: Nexatron Conversations API
  slug: nexatron-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-conversations-api-openapi.yml
- filename: nexatron-io-feedback-api-openapi.yml
  format: yaml
  label: Nexatron Feedback API
  slug: nexatron-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-feedback-api-openapi.yml
- filename: nexatron-io-query-api-openapi.yml
  format: yaml
  label: Nexatron Query API
  slug: nexatron-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-query-api-openapi.yml
- filename: nexatron-io-semantic-api-openapi.yml
  format: yaml
  label: Nexatron Semantic API
  slug: nexatron-io-semantic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexatron-io/openapi/nexatron-io-semantic-api-openapi.yml
consequence_counts:
  read: 16
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nexatron Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Nexatron exposes 33 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nexatron
provider_slug: nexatron-io
slug: nexatron-io-agentic-access
source_filename: nexatron-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nexatron-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 16\n    acting: 17\n  by_consequence:\n    read: 16\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/me\n  method: get\n  operationId: me_api_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/refresh\n  method: post\n  operationId: refresh_token_api_v1_auth_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections\n  method: get\n  operationId: list_connections_api_v1_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections\n  method: post\n  operationId: create_connection_api_v1_connections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/catalog\n  method: get\n  operationId: connector_catalog_api_v1_connections_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/connections/readiness-overview\n  method: get\n  operationId: connection_readiness_overview_api_v1_connections_readiness_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/types\n  method: get\n  operationId: list_connector_types_api_v1_connections_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/{connection_id}\n  method: delete\n  operationId: delete_connection_api_v1_connections__connection_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/connections/{connection_id}\n  method: get\n  operationId: get_connection_api_v1_connections__connection_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/{connection_id}\n  method: patch\n  operationId: update_connection_api_v1_connections__connection_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{connection_id}/readiness\n  method: get\n  operationId: connection_readiness_api_v1_connections__connection_id__readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/connections/{connection_id}/readiness/check\n  method: post\n  operationId: check_connection_readiness_api_v1_connections__connection_id__readiness_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{connection_id}/schema\n  method: get\n  operationId: get_connection_schema_api_v1_connections__connection_id__schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/{connection_id}/test\n  method: post\n  operationId: test_connection_api_v1_connections__connection_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contact/request\n  method: post\n  operationId: contact_request_api_v1_contact_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations\n  method: get\n  operationId: list_conversations_api_v1_conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/archive\n  method: get\n  operationId: conversation_archive_api_v1_conversations_archive_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}\n  method: delete\n  operationId: delete_conversation_api_v1_conversations__conversation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation_api_v1_conversations__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}\n  method: patch\n  operationId: patch_conversation_api_v1_conversations__conversation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversation_id}/context\n  method: get\n  operationId: get_chat_context_api_v1_conversations__conversation_id__context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}/context\n  method: patch\n  operationId: patch_chat_context_api_v1_conversations__conversation_id__context_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversation_id}/messages\n\
  \  method: get\n  operationId: list_messages_api_v1_conversations__conversation_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}/turns/{message_id}\n  method: get\n  operationId: get_turn_status_api_v1_conversations__conversation_id__turns__message_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/feedback\n  method: post\n  operationId: create_feedback_api_v1_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/feedback/chart\n  method: post\n  operationId:\
  \ create_chart_feedback_api_v1_feedback_chart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me/sources\n  method: get\n  operationId: get_my_sources_api_v1_me_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/query\n  method: post\n  operationId: execute_query_api_v1_query_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/query/stream\n  method: post\n  operationId: stream_query_api_v1_query_stream_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/semantic/metrics\n  method: get\n  operationId: list_metrics_api_v1_semantic_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/semantic/metrics\n  method: post\n  operationId: create_metric_api_v1_semantic_metrics_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/semantic/metrics/{metric_id}\n  method: delete\n  operationId: delete_metric_api_v1_semantic_metrics__metric_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/semantic/metrics/{metric_id}\n  method: patch\n  operationId: update_metric_api_v1_semantic_metrics__metric_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nexatron-io/agentic-access/nexatron-io-agentic-access.yml
summary_line: 33 operations · 17 acting
tags:
- Company
- Artificial Intelligence
- Enterprise
- Context
- Data Integration
---
