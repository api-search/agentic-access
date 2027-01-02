---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 19
api_specs:
- filename: talkjs-conversations-api-openapi.yml
  format: yaml
  label: TalkJS Conversations API
  slug: talkjs-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-conversations-api-openapi.yml
- filename: talkjs-import-api-openapi.yml
  format: yaml
  label: TalkJS Import API
  slug: talkjs-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-import-api-openapi.yml
- filename: talkjs-messages-api-openapi.yml
  format: yaml
  label: TalkJS Messages API
  slug: talkjs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-messages-api-openapi.yml
- filename: talkjs-participants-api-openapi.yml
  format: yaml
  label: TalkJS Participants API
  slug: talkjs-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participants-api-openapi.yml
- filename: talkjs-users-api-openapi.yml
  format: yaml
  label: TalkJS Users API
  slug: talkjs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-users-api-openapi.yml
- filename: talkjs-app-metadata-api-openapi.yml
  format: yaml
  label: TalkJS App metadata API
  slug: talkjs-app-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-app-metadata-api-openapi.yml
- filename: talkjs-batch-operations-api-openapi.yml
  format: yaml
  label: TalkJS Batch operations API
  slug: talkjs-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-batch-operations-api-openapi.yml
- filename: talkjs-files-api-openapi.yml
  format: yaml
  label: TalkJS Files API
  slug: talkjs-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-files-api-openapi.yml
- filename: talkjs-notifications-api-openapi.yml
  format: yaml
  label: TalkJS Notifications API
  slug: talkjs-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-notifications-api-openapi.yml
- filename: talkjs-participation-api-openapi.yml
  format: yaml
  label: TalkJS Participation API
  slug: talkjs-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-participation-api-openapi.yml
- filename: talkjs-user-presence-api-openapi.yml
  format: yaml
  label: TalkJS User presence API
  slug: talkjs-user-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkjs/openapi/talkjs-user-presence-api-openapi.yml
consequence_counts:
  physical: 3
  read: 19
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TalkJS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversations/{conversationId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{appId}/conversations/{conversationId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{appId}/conversations/{conversationId}/notifications
operation_count: 52
overview: 'TalkJS exposes 52 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 30 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TalkJS
provider_slug: talkjs
slug: talkjs-agentic-access
source_filename: talkjs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/talkjs-app-metadata-api-openapi.yml, openapi/talkjs-batch-operations-api-openapi.yml,\n  openapi/talkjs-conversations-api-openapi.yml, openapi/talkjs-files-api-openapi.yml, openapi/talkjs-import-api-openapi.yml,\n  openapi/talkjs-messages-api-openapi.yml, openapi/talkjs-notifications-api-openapi.yml, openapi/talkjs-participants-api-openapi.yml,\n  openapi/talkjs-participation-api-openapi.yml, openapi/talkjs-user-presence-api-openapi.yml,\n  openapi/talkjs-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 52\n  by_action_class:\n    connected: 19\n    acting: 33\n  by_consequence:\n    read: 19\n    write: 30\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n\
  - path: /v1/{appId}\n  method: get\n  operationId: getAppMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}\n  method: put\n  operationId: updateAppMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/batch\n  method: post\n  operationId: batchOperations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/conversations\n  method: get\n  operationId: listUserConversations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversationId}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversationId}\n  method: put\n  operationId: createOrUpdateConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}\n\
  \  method: delete\n  operationId: deleteConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/conversations/{conversationId}\n  method: patch\n  operationId: markConversationRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations\n  method: get\n  operationId: listConversationsInApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/conversations/{conversationId}\n\
  \  method: get\n  operationId: getV1ByAppIdConversationsByConversationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/conversations/{conversationId}\n  method: put\n  operationId: putV1ByAppIdConversationsByConversationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}\n  method: delete\n  operationId: deleteV1ByAppIdConversationsByConversationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/readBy/{userId}\n  method: post\n  operationId: markConversationAsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/conversations/{conversationId}/messages\n  method: post\n  operationId: importMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch\n  method: post\n  operationId: batchRequests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversationId}/messages\n  method: post\n  operationId: sendMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n  \
  \    purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/messages/{messageId}\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{conversationId}/messages/{messageId}\n  method: put\n  operationId: editMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/messages/{messageId}\n  method: delete\n  operationId: deleteMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/messages/{messageId}/reactions/{emoji}/{userId}\n  method: put\n  operationId: addReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/messages/{messageId}/reactions/{emoji}/{userId}\n  method: delete\n  operationId: removeReaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/{appId}/conversations/{conversationId}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/messages\n  method: get\n  operationId: getV1ByAppIdConversationsByConversationIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/conversations/{conversationId}/messages\n  method: delete\n  operationId: deleteAllMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/messages/{messageId}\n  method: get\n  operationId: getV1ByAppIdConversationsByConversationIdMessagesByMessageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/conversations/{conversationId}/messages/{messageId}\n  method: put\n  operationId: putV1ByAppIdConversationsByConversationIdMessagesByMessageId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/messages/{messageId}\n  method: delete\n  operationId: deleteV1ByAppIdConversationsByConversationIdMessagesByMessageId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/import/conversations/{conversationId}/messages\n  method: post\n  operationId: importMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/notifications\n  method: post\n  operationId: sendNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/participants/{userId}\n  method: put\n  operationId: joinConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{conversationId}/participants/{userId}\n  method: delete\n  operationId: leaveConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/conversations/{conversationId}\n  method: patch\n  operationId: markConversationRead\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/participants/{userId}\n  method: put\n  operationId: addParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/participants/{userId}\n  method: patch\n  operationId: updateParticipation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/conversations/{conversationId}/participants/{userId}\n  method: delete\n  operationId: removeParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/users/{userId}/sessions\n  method: get\n  operationId: listSessionsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/presences\n  method: post\n  operationId: listOnlineUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: put\n  operationId:\
  \ createOrUpdateUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: put\n  operationId: batchUpdateUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/conversations\n  method: get\n  operationId: listUserConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/presence\n  method: get\n  operationId: getUserPresence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/presence\n  method: put\n  operationId: setUserPresence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/users\n  method: get\n  operationId: getV1ByAppIdUsers\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/users\n  method: put\n  operationId: putV1ByAppIdUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/users/{userId}\n  method: get\n  operationId: getV1ByAppIdUsersByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{appId}/users/{userId}\n  method: put\n  operationId: putV1ByAppIdUsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{appId}/users/{userId}/conversations\n  method: get\n  operationId: listConversationsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/talkjs/agentic-access/talkjs-agentic-access.yml
summary_line: 52 operations · 33 acting
tags:
- Chat
- Messaging
- Communications
- SDK
- Webhook
---
