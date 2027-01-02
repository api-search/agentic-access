---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 28
api_specs:
- filename: chat33-io-account-api-openapi.yml
  format: yaml
  label: Chat33 Account API
  slug: chat33-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-account-api-openapi.yml
- filename: chat33-io-accounts-api-openapi.yml
  format: yaml
  label: Chat33 Accounts API
  slug: chat33-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-accounts-api-openapi.yml
- filename: chat33-io-analytics-api-openapi.yml
  format: yaml
  label: Chat33 Analytics API
  slug: chat33-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-analytics-api-openapi.yml
- filename: chat33-io-api-keys-api-openapi.yml
  format: yaml
  label: Chat33 API Keys API
  slug: chat33-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-api-keys-api-openapi.yml
- filename: chat33-io-approvals-api-openapi.yml
  format: yaml
  label: Chat33 Approvals API
  slug: chat33-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-approvals-api-openapi.yml
- filename: chat33-io-comments-api-openapi.yml
  format: yaml
  label: Chat33 Comments API
  slug: chat33-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-comments-api-openapi.yml
- filename: chat33-io-connect-api-openapi.yml
  format: yaml
  label: Chat33 Connect API
  slug: chat33-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-connect-api-openapi.yml
- filename: chat33-io-flows-api-openapi.yml
  format: yaml
  label: Chat33 Flows API
  slug: chat33-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-flows-api-openapi.yml
- filename: chat33-io-inbox-api-openapi.yml
  format: yaml
  label: Chat33 Inbox API
  slug: chat33-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-inbox-api-openapi.yml
- filename: chat33-io-media-api-openapi.yml
  format: yaml
  label: Chat33 Media API
  slug: chat33-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-media-api-openapi.yml
- filename: chat33-io-posts-api-openapi.yml
  format: yaml
  label: Chat33 Posts API
  slug: chat33-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-posts-api-openapi.yml
- filename: chat33-io-webhooks-api-openapi.yml
  format: yaml
  label: Chat33 Webhooks API
  slug: chat33-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chat33-io/openapi/chat33-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 28
  safety-critical: 1
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Chat33 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /approvals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /conversations/{id}/attachments/upload-url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/test
operation_count: 60
overview: 'Chat33 exposes 60 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read, 28 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chat33
provider_slug: chat33-io
slug: chat33-io-agentic-access
source_filename: chat33-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/chat33-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 28\n    acting: 32\n  by_consequence:\n    read: 28\n    write: 28\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /conversations/{id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/automation\n  method: post\n  operationId: setConversationAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{id}/messages/{messageId}/media\n  method: get\n  operationId: getMessageMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/messages\n  method:\
  \ get\n  operationId: getConversationMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/{id}/attachments/upload-url\n  method: post\n  operationId: createConversationAttachmentUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{id}/reply\n  method: post\n  operationId: replyToConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: getMessageWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    - inbox:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: put\n  operationId: setMessageWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:read\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: delete\n  operationId: deleteMessageWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:read\n    - inbox:write\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/test\n  method: post\n  operationId: testMessageWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - inbox:read\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversations/{id}/read\n  method: post\n  operationId: markConversationRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - inbox:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /posts/{id}/comments\n  method: get\n  operationId: listPostComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - comments:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}/comments/{commentId}/reply\n  method: post\n  operationId: replyToPostComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/comments/{commentId}/hide\n  method: post\n  operationId: hidePostComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - comments:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{id}\n  method: delete\n  operationId: disconnectAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles\n  method: get\n  operationId: listProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - connect:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles\n  method: post\n  operationId: createProfile\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connect:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/{id}\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - connect:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{id}\n  method: patch\n  operationId: updateProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connect:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/{id}\n  method: delete\n  operationId: deleteProfile\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connect:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect\n  method: post\n  operationId: createConnectLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connect:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/connections\n  method: get\n  operationId: getBillingConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/slots\n  method: post\n  operationId:\
  \ buyConnectionSlots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - connect:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/validate\n  method: post\n  operationId: validatePost\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/summary\n  method: get\n  operationId: postsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: patch\n  operationId: updatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/duplicate\n  method: post\n  operationId: duplicatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/thread\n  method: get\n  operationId: getPostThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /posts/{id}/thread\n  method: post\n  operationId: addPostNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /approvals\n  method: get\n  operationId: listApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /approvals\n  method: post\n  operationId: requestApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /approvals/{id}/decision\n  method: post\n  operationId: decideApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/logs\n  method: get\n  operationId: getPostLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /media/upload-url\n  method: post\n  operationId: createMediaUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/upload-url/complete\n  method: post\n  operationId: completeMediaMultipartUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows\n  method: get\n  operationId: listFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows\n  method: post\n  operationId: createFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flows:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}\n  method: get\n  operationId: getFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/{id}\n  method: patch\n  operationId: updateFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flows:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}\n  method: delete\n  operationId: deleteFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flows:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/{id}/stats\n  method: get\n  operationId: getFlowStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/{id}/follow-stats\n  method: get\n  operationId: getFlowFollowStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/check\n  method: post\n  operationId: checkFlow\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flows:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /flows/features\n  method: get\n  operationId: getFlowFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flows/keyword-conflicts\n  method: get\n  operationId: listKeywordConflicts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flow-templates\n  method: get\n  operationId: listFlowTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - flows:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flow-templates/{id}/use\n  method: post\n  operationId: useFlowTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - flows:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}/platform-posts\n  method: get\n  operationId: listPlatformPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/posts\n  method: get\n  operationId: getPostAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method:\
  \ post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chat33-io/agentic-access/chat33-io-agentic-access.yml
summary_line: 60 operations · 32 acting · 1 human-in-the-loop
tags:
- Company
- Social Media
- Instagram
- DM Automation
- Social Media Scheduling
- Chatbots
- MCP
- Marketing Automation
---
