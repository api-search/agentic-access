---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 32
api_specs:
- filename: blotato-accounts-api-openapi.yml
  format: yaml
  label: Blotato Accounts API
  slug: blotato-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-accounts-api-openapi.yml
- filename: blotato-analytics-api-openapi.yml
  format: yaml
  label: Blotato Analytics API
  slug: blotato-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-analytics-api-openapi.yml
- filename: blotato-automations-api-openapi.yml
  format: yaml
  label: Blotato Automations API
  slug: blotato-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-automations-api-openapi.yml
- filename: blotato-billing-api-openapi.yml
  format: yaml
  label: Blotato Billing API
  slug: blotato-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-billing-api-openapi.yml
- filename: blotato-comments-api-openapi.yml
  format: yaml
  label: Blotato Comments API
  slug: blotato-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-comments-api-openapi.yml
- filename: blotato-messaging-api-openapi.yml
  format: yaml
  label: Blotato Messaging API
  slug: blotato-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-messaging-api-openapi.yml
- filename: blotato-publishing-api-openapi.yml
  format: yaml
  label: Blotato Publishing API
  slug: blotato-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-publishing-api-openapi.yml
- filename: blotato-video-api-openapi.yml
  format: yaml
  label: Blotato Video API
  slug: blotato-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blotato/openapi/blotato-video-api-openapi.yml
consequence_counts:
  physical: 1
  read: 32
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blotato Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/messages
operation_count: 50
overview: 'Blotato exposes 50 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blotato
provider_slug: blotato
slug: blotato-agentic-access
source_filename: blotato-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/blotato-accounts-api-openapi.yml, openapi/blotato-analytics-api-openapi.yml,\n  openapi/blotato-automations-api-openapi.yml, openapi/blotato-billing-api-openapi.yml, openapi/blotato-comments-api-openapi.yml,\n  openapi/blotato-media-api-openapi.yml, openapi/blotato-messaging-api-openapi.yml, openapi/blotato-posts-api-openapi.yml,\n  openapi/blotato-publishing-api-openapi.yml, openapi/blotato-video-api-openapi.yml, openapi/blotato-visuals-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 32\n    acting: 18\n  by_consequence:\n    read: 32\n    write: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /users/me\n\
  \  method: get\n  operationId: getCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me/accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/me/accounts/{accountId}/subaccounts\n  method: get\n  operationId: listSubaccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/pinterest/boards\n  method: get\n  operationId: listPinterestBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/posts/{id}/analytics\n  method: get\n  operationId: getV2PostsByIdAnalytics\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/analytics\n  method: get\n  operationId: getV2Analytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/analytics/platforms\n  method: get\n  operationId: getV2AnalyticsPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/analytics/summary\n  method: get\n  operationId: getV2AnalyticsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dm-automations\n  method: get\n  operationId: getV2DmAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/dm-automations\n  method: post\n  operationId: postV2DmAutomations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/dm-automations/{id}\n  method: get\n  operationId: getV2DmAutomationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dm-automations/{id}\n  method: patch\n  operationId: patchV2DmAutomationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/dm-automations/{id}\n\
  \  method: delete\n  operationId: deleteV2DmAutomationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/dm-automations/{id}/runs\n  method: get\n  operationId: getV2DmAutomationsByIdRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dm-automations/{id}/logs\n  method: get\n  operationId: getV2DmAutomationsByIdLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dm-automations/{id}/analytics\n  method: get\n  operationId: getV2DmAutomationsByIdAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dm-automations/{flowId}/triggers/{triggerId}\n  method: patch\n  operationId: patchV2DmAutomationsByFlowIdTriggersByTriggerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/credits\n  method: get\n  operationId: getV2Credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/credits\n  method: post\n  operationId: postV2Credits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/comments\n  method: get\n  operationId: getV2Comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/comments\n  method: post\n  operationId: postV2Comments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/comments/{commentId}\n  method: get\n  operationId: getV2CommentsByCommentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations\n  method: get\n  operationId: getV2Conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/{conversationId}\n  method: get\n  operationId: getV2ConversationsByConversationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/messages\n  method: get\n  operationId: getV2Messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/messages\n  method: post\n  operationId: postV2Messages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/messages/{messageId}\n  method: get\n  operationId: getV2MessagesByMessageId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: publishPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{postSubmissionId}\n  method: get\n  operationId: getPostStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/media\n  method: post\n  operationId: postV2Media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/media/uploads\n  method: post\n  operationId: postV2MediaUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/posts\n  method: get\n  operationId: getV2Posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/posts\n  method: post\n  operationId:\
  \ postV2Posts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/posts/{postSubmissionId}\n  method: get\n  operationId: getV2PostsByPostSubmissionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published-posts\n  method: get\n  operationId: getV2PublishedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published-posts/{id}\n  method: get\n  operationId: getV2PublishedPostsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/schedules\n  method: get\n  operationId: getV2Schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/schedules/{id}\n  method: get\n  operationId: getV2SchedulesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/schedules/{id}\n  method: patch\n  operationId: patchV2SchedulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/schedules/{id}\n  method: delete\n  operationId: deleteV2SchedulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/source-resolutions-v3\n  method: post\n  operationId: postV2SourceResolutionsV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/source-resolutions-v3/{id}\n  method: get\n  operationId: getV2SourceResolutionsV3ById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/videos/{id}\n  method: delete\n  operationId: deleteV2VideosById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/videos/creations/{id}\n  method: get\n  operationId: getV2VideosCreationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/videos/from-templates\n  method: post\n  operationId: postV2VideosFromTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/videos/templates\n  method: get\n  operationId: getV2VideosTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/templates\n  method: get\n  operationId:\
  \ listVisualTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/from-templates\n  method: post\n  operationId: createVisual\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/creations/{id}\n  method: get\n  operationId: getVisualStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blotato/agentic-access/blotato-agentic-access.yml
summary_line: 50 operations · 18 acting
tags:
- Social Media
- Publishing
- AI Content
- Automation
- Content Creation
---
