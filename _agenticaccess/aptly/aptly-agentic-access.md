---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 45
api_specs:
- filename: aptly-app-api-openapi.yml
  format: yaml
  label: Aptly App API
  slug: aptly-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-app-api-openapi.yml
- filename: aptly-board-api-openapi.yml
  format: yaml
  label: Aptly Board API
  slug: aptly-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-board-api-openapi.yml
- filename: aptly-boards-api-openapi.yml
  format: yaml
  label: Aptly Boards API
  slug: aptly-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-boards-api-openapi.yml
- filename: aptly-cards-api-openapi.yml
  format: yaml
  label: Aptly Cards API
  slug: aptly-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-cards-api-openapi.yml
- filename: aptly-company-api-openapi.yml
  format: yaml
  label: Aptly Company API
  slug: aptly-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-company-api-openapi.yml
- filename: aptly-contacts-api-openapi.yml
  format: yaml
  label: Aptly Contacts API
  slug: aptly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-contacts-api-openapi.yml
- filename: aptly-email-api-openapi.yml
  format: yaml
  label: Aptly Email API
  slug: aptly-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-email-api-openapi.yml
- filename: aptly-files-api-openapi.yml
  format: yaml
  label: Aptly Files API
  slug: aptly-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-files-api-openapi.yml
- filename: aptly-inboxes-api-openapi.yml
  format: yaml
  label: Aptly Inboxes API
  slug: aptly-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-inboxes-api-openapi.yml
- filename: aptly-knowledge-api-openapi.yml
  format: yaml
  label: Aptly Knowledge API
  slug: aptly-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-knowledge-api-openapi.yml
- filename: aptly-routinggroups-api-openapi.yml
  format: yaml
  label: Aptly RoutingGroups API
  slug: aptly-routinggroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-routinggroups-api-openapi.yml
- filename: aptly-schema-api-openapi.yml
  format: yaml
  label: Aptly Schema API
  slug: aptly-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-schema-api-openapi.yml
- filename: aptly-tasks-api-openapi.yml
  format: yaml
  label: Aptly Tasks API
  slug: aptly-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-tasks-api-openapi.yml
- filename: aptly-templates-api-openapi.yml
  format: yaml
  label: Aptly Templates API
  slug: aptly-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-templates-api-openapi.yml
- filename: aptly-users-api-openapi.yml
  format: yaml
  label: Aptly Users API
  slug: aptly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-users-api-openapi.yml
- filename: aptly-docs-api-openapi.yml
  format: yaml
  label: Aptly Docs API
  slug: aptly-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-docs-api-openapi.yml
- filename: aptly-tours-api-openapi.yml
  format: yaml
  label: Aptly Tours API
  slug: aptly-tours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-tours-api-openapi.yml
- filename: aptly-webforms-api-openapi.yml
  format: yaml
  label: Aptly Web Forms API
  slug: aptly-webforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptly/openapi/aptly-webforms-api-openapi.yml
consequence_counts:
  physical: 1
  read: 45
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Aptly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/email/send
operation_count: 81
overview: 'Aptly exposes 81 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 35 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Aptly
provider_slug: aptly
slug: aptly-agentic-access
source_filename: aptly-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aptly-app-api-openapi.yml, openapi/aptly-board-api-openapi.yml, openapi/aptly-boards-api-openapi.yml,\n  openapi/aptly-cards-api-openapi.yml, openapi/aptly-company-api-openapi.yml, openapi/aptly-contacts-api-openapi.yml,\n  openapi/aptly-docs-api-openapi.yml, openapi/aptly-email-api-openapi.yml, openapi/aptly-files-api-openapi.yml,\n  openapi/aptly-inboxes-api-openapi.yml, openapi/aptly-knowledge-api-openapi.yml, openapi/aptly-routinggroups-api-openapi.yml,\n  openapi/aptly-schema-api-openapi.yml, openapi/aptly-tasks-api-openapi.yml, openapi/aptly-templates-api-openapi.yml,\n  openapi/aptly-tours-api-openapi.yml, openapi/aptly-users-api-openapi.yml, openapi/aptly-webforms-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 81\n  by_action_class:\n    acting: 36\n    connected: 45\n  by_consequence:\n    write: 35\n    read: 45\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/app/verify\n  method: post\n  operationId: verifyDelegateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/app/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}\n  method: delete\n  operationId: archiveBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/merge-fields\n  method: get\n  operationId: listBoardMergeFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/tabViews\n  method: post\n  operationId: postTabView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/tabView\n  method: post\n  operationId: postTabViewLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/verify-user\n  method: post\n  operationId: verifyAppUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/webhook\n  method: post\n  operationId: setBoardWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/webhook\n  method: delete\n  operationId: deleteBoardWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration\n  method: get\n  operationId: getBoardConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/automations\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/card-rules\n  method: get\n  operationId: listCardRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/options\n  method: get\n  operationId: getBoardOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/fields\n  method: get\n  operationId: listBoardFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/fields\n  method: post\n  operationId: addBoardField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/mirror-fields\n  method: post\n  operationId: addBoardMirrorField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/fields/{fieldUuid}\n  method: put\n  operationId: updateBoardField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/fields/{fieldUuid}\n  method: delete\n\
  \  operationId: deleteBoardField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/shares\n  method: get\n  operationId: getBoardShares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/theme\n  method: get\n  operationId: getBoardTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/configuration/theme\n  method: patch\n  operationId: updateBoardTheme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/configuration/filters\n  method: get\n  operationId: getBoardFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards\n  method: get\n  operationId: listBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards\n  method: post\n  operationId: createBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/list\n  method: post\n  operationId: listBoardCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}\n  method: get\n  operationId: listCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}\n  method: post\n  operationId: createCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/board/{boardId}/{cardId}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/{cardId}\n  method: delete\n  operationId: deleteCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/{cardId}/comments\n  method: get\n  operationId: listComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/{cardId}/contacts\n  method: get\n  operationId: listCardContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/{boardId}/{cardId}/comment\n  method: post\n  operationId: postComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/{boardId}/{cardId}/file\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/company/info\n  method: get\n  operationId: getCompanyInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/contacts/conversations\n  method: post\n  operationId: getConversationsForContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contacts/{contactId}/conversations\n  method: get\n  operationId: getContactConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contacts\n  method: post\n  operationId: upsertContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/contacts/by-email\n  method: post\n  operationId: getContactsByEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contacts/verify-email\n  method: post\n  operationId: initiateContactVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contacts/verify-email/{requestId}/confirm\n  method: post\n  operationId: confirmContactVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/contacts/{contactId}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contacts/{contactId}\n  method: post\n  operationId: updateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contacts/{contactId}/sentiment\n  method: get\n  operationId: getContactSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/docs/openapi\n  method: get\n  operationId: getPublicOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/email/create-draft\n  method: post\n  operationId: createEmailDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/email/send\n  method: post\n  operationId: sendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/files/upload-url\n  method: post\n  operationId: getFileUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/files/upload-complete\n  method: post\n  operationId: completeFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/inboxes\n  method: get\n  operationId: listInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/inboxes/{channelId}/messages\n  method: get\n  operationId: listInboxMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/inboxes/{channelId}/analytics\n  method: get\n  operationId: getInboxAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/inboxes/{channelId}/trends\n  method: get\n  operationId: getInboxTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/inboxes/{channelId}/health\n  method: get\n  operationId: getInboxHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/inboxes/{channelId}/drafts\n  method: get\n  operationId: listInboxDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/create\n  method: post\n\
  \  operationId: createKnowledgeDoc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/knowledge/list\n  method: get\n  operationId: listKnowledgeDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/tree\n  method: get\n  operationId: getKnowledgeTree\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/{id}/children\n  method: get\n  operationId: getKnowledgeDocChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/knowledge/{id}\n  method: get\n  operationId: getKnowledgeDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/{id}\n  method: put\n  operationId: updateKnowledgeDoc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/routing-groups\n  method: get\n  operationId: listRoutingGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/routing-groups/create\n  method: post\n  operationId: createRoutingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/routing-groups/{id}\n  method: put\n  operationId: updateRoutingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/routing-groups/{id}/archive\n  method: post\n  operationId: archiveRoutingGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/schema/{boardId}\n  method: get\n  operationId: getSchema\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/search\n  method: post\n  operationId: searchTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/{taskId}\n  method: put\n  operationId: updateTask\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates/{id}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/templates/{id}\n  method: put\n  operationId: editTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tours/feedback\n  method: get\n  operationId: listTourFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tours/{showingId}/feedback\n  method: get\n  operationId: getTourFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/users/{userId}/inboxes\n  method: get\n  operationId: listUserInboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/web-forms/{formId}\n  method: post\n  operationId: submitWebForm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aptly/agentic-access/aptly-agentic-access.yml
summary_line: 81 operations · 36 acting
tags:
- Company
- Cloud Saas
- Property Management
- Real Estate
- PropTech
- CRM
- Workflow Automation
- AI Agents
- Communications
- MCP
---
