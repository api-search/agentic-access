---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 19
api_specs:
- filename: honcho-dev-apps-api-openapi.yml
  format: yaml
  label: Honcho Apps API
  slug: honcho-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-apps-api-openapi.yml
- filename: honcho-dev-collections-api-openapi.yml
  format: yaml
  label: Honcho Collections API
  slug: honcho-dev-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-collections-api-openapi.yml
- filename: honcho-dev-documents-api-openapi.yml
  format: yaml
  label: Honcho Documents API
  slug: honcho-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-documents-api-openapi.yml
- filename: honcho-dev-keys-api-openapi.yml
  format: yaml
  label: Honcho Keys API
  slug: honcho-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-keys-api-openapi.yml
- filename: honcho-dev-messages-api-openapi.yml
  format: yaml
  label: Honcho Messages API
  slug: honcho-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-messages-api-openapi.yml
- filename: honcho-dev-metamessages-api-openapi.yml
  format: yaml
  label: Honcho Metamessages API
  slug: honcho-dev-metamessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-metamessages-api-openapi.yml
- filename: honcho-dev-sessions-api-openapi.yml
  format: yaml
  label: Honcho Sessions API
  slug: honcho-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-sessions-api-openapi.yml
- filename: honcho-dev-users-api-openapi.yml
  format: yaml
  label: Honcho Users API
  slug: honcho-dev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-users-api-openapi.yml
consequence_counts:
  read: 19
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Honcho Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Honcho exposes 41 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Honcho
provider_slug: honcho-dev
slug: honcho-dev-agentic-access
source_filename: honcho-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/honcho-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 19\n    acting: 22\n  by_consequence:\n    read: 19\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/apps\n  method: get\n  operationId: get_app_v1_apps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps\n  method: post\n  operationId: create_app_v1_apps_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/list\n  method: post\n  operationId: get_all_apps_v1_apps_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/name/{name}\n  method: get\n  operationId: get_app_by_name_v1_apps_name__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/get_or_create/{name}\n  method: get\n  operationId: get_or_create_app_v1_apps_get_or_create__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}\n  method: put\n  operationId: update_app_v1_apps__app_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users\n  method: post\n  operationId: create_user_v1_apps__app_id__users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users\n  method: get\n  operationId: get_user_v1_apps__app_id__users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/list\n  method: post\n  operationId: get_users_v1_apps__app_id__users_list_post\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/name/{name}\n  method: get\n  operationId: get_user_by_name_v1_apps__app_id__users_name__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/get_or_create/{name}\n  method: get\n  operationId: get_or_create_user_v1_apps__app_id__users_get_or_create__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}\n  method: put\n  operationId: update_user_v1_apps__app_id__users__user_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions\n  method: get\n  operationId: get_session_v1_apps__app_id__users__user_id__sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/sessions\n  method: post\n  operationId: create_session_v1_apps__app_id__users__user_id__sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/list\n  method: post\n  operationId: get_sessions_v1_apps__app_id__users__user_id__sessions_list_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}\n  method: put\n  operationId: update_session_v1_apps__app_id__users__user_id__sessions__session_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}\n  method: delete\n  operationId: delete_session_v1_apps__app_id__users__user_id__sessions__session_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/chat\n  method: post\n  operationId: chat_v1_apps__app_id__users__user_id__sessions__session_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/clone\n  method: get\n  operationId: clone_session_v1_apps__app_id__users__user_id__sessions__session_id__clone_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/messages\n  method: post\n  operationId: create_message_for_session_v1_apps__app_id__users__user_id__sessions__session_id__messages_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/messages/batch\n  method: post\n  operationId: create_batch_messages_for_session_v1_apps__app_id__users__user_id__sessions__session_id__messages_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/messages/list\n  method: post\n  operationId: get_messages_v1_apps__app_id__users__user_id__sessions__session_id__messages_list_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/messages/{message_id}\n  method: get\n  operationId: get_message_v1_apps__app_id__users__user_id__sessions__session_id__messages__message_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/sessions/{session_id}/messages/{message_id}\n  method: put\n  operationId: update_message_v1_apps__app_id__users__user_id__sessions__session_id__messages__message_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/metamessages\n  method: post\n  operationId: create_metamessage_v1_apps__app_id__users__user_id__metamessages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/metamessages/list\n  method: post\n  operationId: get_metamessages_v1_apps__app_id__users__user_id__metamessages_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/metamessages/{metamessage_id}\n  method: get\n  operationId: get_metamessage_v1_apps__app_id__users__user_id__metamessages__metamessage_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/metamessages/{metamessage_id}\n  method: put\n  operationId: update_metamessage_v1_apps__app_id__users__user_id__metamessages__metamessage_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections\n  method: get\n  operationId: get_collection_v1_apps__app_id__users__user_id__collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections\n  method: post\n  operationId: create_collection_v1_apps__app_id__users__user_id__collections_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections/list\n  method: post\n  operationId: get_collections_v1_apps__app_id__users__user_id__collections_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections/name/{name}\n  method: get\n  operationId: get_collection_by_name_v1_apps__app_id__users__user_id__collections_name__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}\n  method: put\n\
  \  operationId: update_collection_v1_apps__app_id__users__user_id__collections__collection_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}\n  method: delete\n  operationId: delete_collection_v1_apps__app_id__users__user_id__collections__collection_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents/list\n  method: post\n  operationId: get_documents_v1_apps__app_id__users__user_id__collections__collection_id__documents_list_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents/{document_id}\n  method: get\n  operationId: get_document_v1_apps__app_id__users__user_id__collections__collection_id__documents__document_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents/{document_id}\n  method: put\n  operationId: update_document_v1_apps__app_id__users__user_id__collections__collection_id__documents__document_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents/{document_id}\n  method: delete\n  operationId: delete_document_v1_apps__app_id__users__user_id__collections__collection_id__documents__document_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents/query\n  method: post\n  operationId: query_documents_v1_apps__app_id__users__user_id__collections__collection_id__documents_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/users/{user_id}/collections/{collection_id}/documents\n  method: post\n  operationId:\
  \ create_document_v1_apps__app_id__users__user_id__collections__collection_id__documents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: post\n  operationId: create_key_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/honcho-dev/agentic-access/honcho-dev-agentic-access.yml
summary_line: 41 operations · 22 acting
tags:
- Artificial Intelligence
- Memory
- Open Source
- Agents
- Platform
---
