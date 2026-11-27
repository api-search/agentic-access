---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 55
api_specs:
- filename: postlake-dev-account-api-openapi.yml
  format: yaml
  label: postlake-dev Account API
  slug: postlake-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-account-api-openapi.yml
- filename: postlake-dev-analytics-api-openapi.yml
  format: yaml
  label: postlake-dev Analytics API
  slug: postlake-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-analytics-api-openapi.yml
- filename: postlake-dev-channels-api-openapi.yml
  format: yaml
  label: postlake-dev Channels API
  slug: postlake-dev-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-channels-api-openapi.yml
- filename: postlake-dev-connect-api-openapi.yml
  format: yaml
  label: postlake-dev Connect API
  slug: postlake-dev-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-connect-api-openapi.yml
- filename: postlake-dev-credentials-api-openapi.yml
  format: yaml
  label: postlake-dev Credentials API
  slug: postlake-dev-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-credentials-api-openapi.yml
- filename: postlake-dev-discovery-api-openapi.yml
  format: yaml
  label: postlake-dev Discovery API
  slug: postlake-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-discovery-api-openapi.yml
- filename: postlake-dev-engaging-api-openapi.yml
  format: yaml
  label: postlake-dev Engaging API
  slug: postlake-dev-engaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-engaging-api-openapi.yml
- filename: postlake-dev-live-video-api-openapi.yml
  format: yaml
  label: postlake-dev Live Video API
  slug: postlake-dev-live-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-live-video-api-openapi.yml
- filename: postlake-dev-mcp-api-openapi.yml
  format: yaml
  label: postlake-dev MCP API
  slug: postlake-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-mcp-api-openapi.yml
- filename: postlake-dev-media-api-openapi.yml
  format: yaml
  label: postlake-dev Media API
  slug: postlake-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-media-api-openapi.yml
- filename: postlake-dev-messages-api-openapi.yml
  format: yaml
  label: postlake-dev Messages API
  slug: postlake-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-messages-api-openapi.yml
- filename: postlake-dev-openapi-json-api-openapi.yml
  format: yaml
  label: postlake-dev Openapi.json API
  slug: postlake-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-openapi-json-api-openapi.yml
- filename: postlake-dev-platform-api-openapi.yml
  format: yaml
  label: postlake-dev Platform API
  slug: postlake-dev-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-platform-api-openapi.yml
- filename: postlake-dev-platforms-api-openapi.yml
  format: yaml
  label: postlake-dev Platforms API
  slug: postlake-dev-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-platforms-api-openapi.yml
- filename: postlake-dev-posts-api-openapi.yml
  format: yaml
  label: postlake-dev Posts API
  slug: postlake-dev-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-posts-api-openapi.yml
- filename: postlake-dev-profiles-api-openapi.yml
  format: yaml
  label: postlake-dev Profiles API
  slug: postlake-dev-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-profiles-api-openapi.yml
- filename: postlake-dev-reading-api-openapi.yml
  format: yaml
  label: postlake-dev Reading API
  slug: postlake-dev-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-reading-api-openapi.yml
- filename: postlake-dev-social-accounts-api-openapi.yml
  format: yaml
  label: postlake-dev Social Accounts API
  slug: postlake-dev-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-social-accounts-api-openapi.yml
- filename: postlake-dev-webhooks-api-openapi.yml
  format: yaml
  label: postlake-dev Webhooks API
  slug: postlake-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlake-dev/openapi/postlake-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 55
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: postlake-dev Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/conversations/{id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/test
operation_count: 102
overview: 'postlake-dev exposes 102 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read, 45 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: postlake-dev
provider_slug: postlake-dev
slug: postlake-dev-agentic-access
source_filename: postlake-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/postlake-dev-account-api-openapi.yml, openapi/postlake-dev-analytics-api-openapi.yml,\n  openapi/postlake-dev-channels-api-openapi.yml, openapi/postlake-dev-connect-api-openapi.yml,\n  openapi/postlake-dev-credentials-api-openapi.yml, openapi/postlake-dev-discovery-api-openapi.yml,\n  openapi/postlake-dev-engaging-api-openapi.yml, openapi/postlake-dev-live-video-api-openapi.yml,\n  openapi/postlake-dev-mcp-api-openapi.yml, openapi/postlake-dev-media-api-openapi.yml, openapi/postlake-dev-messages-api-openapi.yml,\n  openapi/postlake-dev-openapi-json-api-openapi.yml, openapi/postlake-dev-platform-api-openapi.yml,\n  openapi/postlake-dev-platforms-api-openapi.yml, openapi/postlake-dev-posts-api-openapi.yml,\n  openapi/postlake-dev-profiles-api-openapi.yml, openapi/postlake-dev-reading-api-openapi.yml,\n  openapi/postlake-dev-social-accounts-api-openapi.yml, openapi/postlake-dev-webhooks-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 102\n  by_action_class:\n    connected: 55\n    acting: 47\n  by_consequence:\n    read: 55\n    write: 45\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me/limits\n  method: get\n  operationId: getV1MeLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me/agent\n  method: patch\n  operationId: patchV1MeAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/social-accounts/{id}/profile\n  method: patch\n  operationId: patchV1SocialAccountsByIdProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: patch\n  operationId: patchV1Me\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/export\n  method: get\n  operationId: getV1AccountExport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit\n  method: get\n  operationId: getV1Audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-preferences\n  method: get\n  operationId: getV1EmailPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-preferences\n  method: patch\n  operationId: patchV1EmailPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/analytics\n  method: get\n  operationId: getV1PostsByIdAnalytics\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/refresh\n  method: post\n  operationId: postV1AnalyticsRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/refresh\n  method: get\n  operationId: getV1AnalyticsRefresh\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics\n  method: get\n  operationId: getV1Analytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/methodology\n  method:\
  \ get\n  operationId: getV1AnalyticsMethodology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/webhook\n  method: post\n  operationId: postV1SocialAccountsByIdWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/webhook\n  method: get\n  operationId: getV1SocialAccountsByIdWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/posts\n  method: get\n  operationId: getV1SocialAccountsByIdPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/tagged\n  method: get\n  operationId: getV1SocialAccountsByIdTagged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/allowance\n  method: get\n  operationId: getV1SocialAccountsByIdAllowance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/ad-accounts\n  method: get\n  operationId: getV1SocialAccountsByIdAdAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/branded-partners\n  method: get\n  operationId: getV1SocialAccountsByIdBrandedPartners\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/partnership-permissions\n  method: get\n  operationId: getV1SocialAccountsByIdPartnershipPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/partnership-permissions\n  method: post\n  operationId: postV1SocialAccountsByIdPartnershipPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/branded-content-posts\n  method: get\n  operationId: getV1SocialAccountsByIdBrandedContentPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/events\n  method: post\n  operationId: postV1SocialAccountsByIdEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/events\n  method: get\n  operationId: getV1SocialAccountsByIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/products\n  method: get\n  operationId: getV1SocialAccountsByIdProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect-link\n  method: post\n  operationId:\
  \ postV1ConnectLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/app-link\n  method: post\n  operationId: postV1AppLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials\n  method: post\n  operationId: postV1Credentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/credentials\n  method: get\n  operationId: getV1Credentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{platform}\n  method: delete\n  operationId: deleteV1CredentialsByPlatform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/discover/posts\n  method: get\n  operationId: getV1DiscoverPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/profiles/{handle}\n  method: get\n  operationId: getV1DiscoverProfilesByHandle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/profiles/{handle}/posts\n  method: get\n  operationId: getV1DiscoverProfilesByHandlePosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/creators\n  method: get\n  operationId: getV1DiscoverCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/places\n  method: get\n  operationId: getV1DiscoverPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/comments/{id}/replies\n  method: post\n  operationId: postV1CommentsByIdReplies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engagements\n  method: post\n  operationId: postV1Engagements\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/live-broadcasts\n  method: get\n  operationId: getV1SocialAccountsByIdLiveBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/live-broadcasts\n  method: post\n  operationId: postV1SocialAccountsByIdLiveBroadcasts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/live-broadcasts/{liveId}/start\n  method: post\n  operationId: postV1SocialAccountsByIdLiveBroadcastsByLiveIdStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/live-broadcasts/{liveId}\n  method: get\n  operationId: getV1SocialAccountsByIdLiveBroadcastsByLiveId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/live-broadcasts/{liveId}/end\n  method: post\n  operationId: postV1SocialAccountsByIdLiveBroadcastsByLiveIdEnd\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp\n  method: post\n  operationId: postV1Mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/policy\n  method: get\n  operationId: getV1MediaPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}\n  method: delete\n  operationId: deleteV1MediaById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/{id}\n  method: get\n  operationId: getV1MediaById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}/deletion\n  method: get\n  operationId: getV1MediaByIdDeletion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/upload\n  method: put\n  operationId: putMediaUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media\n \
  \ method: get\n  operationId: getV1Media\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media\n  method: post\n  operationId: postV1Media\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/batch\n  method: post\n  operationId: postV1MediaBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations\n  method: get\n  operationId: getV1Conversations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations\n  method: post\n  operationId: postV1Conversations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{id}/messages\n  method: get\n  operationId: getV1ConversationsByIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{id}/messages\n  method: post\n  operationId: postV1ConversationsByIdMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{id}/read\n  method: post\n  operationId: postV1ConversationsByIdRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changelog\n  method: get\n  operationId: getV1Changelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platforms\n  method: get\n  operationId: getV1Platforms\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platforms/{platform}\n  method: get\n  operationId: getV1PlatformsByPlatform\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/validate\n  method: post\n  operationId: postV1PostsValidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: post\n  operationId: postV1Posts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n  operationId: getV1Posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/cadence/preview\n  method: post\n  operationId: postV1PostsCadencePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/calendar\n  method: post\n  operationId: postV1PostsCalendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/bulk\n  method: patch\n  operationId: patchV1PostsBulk\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/idempotency/{key}\n  method: get\n  operationId: getIdempotencyReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/bulk/cancel\n  method: post\n  operationId: postV1PostsBulkCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/cancel\n  method: post\n  operationId: postV1PostsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/deletion\n  method: get\n  operationId: getV1PostsByIdDeletion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: get\n  operationId: getV1PostsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: patch\n  operationId: patchV1PostsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n\
  \  method: delete\n  operationId: deleteV1PostsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/refresh\n  method: post\n  operationId: postV1PostsByIdRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/publish\n  method: post\n  operationId: postV1PostsByIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}\n  method: patch\n  operationId: patchV1ProfilesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}\n  method: delete\n  operationId: deleteV1ProfilesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles\n  method: post\n  operationId: postV1Profiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles\n  method: get\n  operationId: getV1Profiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications\n  method: get\n  operationId: getV1Notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/seen\n  method: post\n  operationId: postV1NotificationsSeen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/comments\n  method: get\n  operationId: getV1PostsByIdComments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/comments/{id}/hide\n  method: post\n  operationId: postV1CommentsByIdHide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/comments/{id}\n  method: delete\n  operationId: deleteV1CommentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/following\n  method: get\n  operationId: getV1SocialAccountsByIdFollowing\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/followers\n  method: get\n  operationId: getV1SocialAccountsByIdFollowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/connect\n  method: post\n  operationId: postV1SocialAccountsConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts\n  method: get\n  operationId: getV1SocialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/disconnect-preview\n\
  \  method: get\n  operationId: getV1SocialAccountsByIdDisconnectPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}\n  method: get\n  operationId: getV1SocialAccountsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}\n  method: delete\n  operationId: deleteV1SocialAccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/targets\n  method: get\n  operationId: getV1SocialAccountsByIdTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/facebook-pages/search\n  method: get\n  operationId: getV1SocialAccountsByIdFacebookPagesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}/publish-info\n  method: get\n  operationId: getV1SocialAccountsByIdPublishInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId:\
  \ getV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: postV1WebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/deliveries\n  method: get\n  operationId:\
  \ getV1WebhooksDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries/{id}/replay\n  method: post\n  operationId: postV1WebhooksDeliveriesByIdReplay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/postlake-dev/agentic-access/postlake-dev-agentic-access.yml
summary_line: 102 operations · 47 acting
tags:
- Company
- Social Media
- AI Agents
- MCP
- Software-as-a-Service
- Automation
- Publishing
---
