---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 40
api_specs:
- filename: arena-actions-api-openapi.yml
  format: yaml
  label: Arena Actions API
  slug: arena-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-actions-api-openapi.yml
- filename: arena-analytics-api-openapi.yml
  format: yaml
  label: Arena Analytics API
  slug: arena-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-analytics-api-openapi.yml
- filename: arena-authentication-api-openapi.yml
  format: yaml
  label: Arena Authentication API
  slug: arena-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-authentication-api-openapi.yml
- filename: arena-bans-api-openapi.yml
  format: yaml
  label: Arena Bans API
  slug: arena-bans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-bans-api-openapi.yml
- filename: arena-blogs-api-openapi.yml
  format: yaml
  label: Arena Blogs API
  slug: arena-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-blogs-api-openapi.yml
- filename: arena-channels-api-openapi.yml
  format: yaml
  label: Arena Channels API
  slug: arena-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-channels-api-openapi.yml
- filename: arena-chats-api-openapi.yml
  format: yaml
  label: Arena Chats API
  slug: arena-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-chats-api-openapi.yml
- filename: arena-commerce-ais-api-openapi.yml
  format: yaml
  label: Arena Commerce Ais API
  slug: arena-commerce-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-commerce-ais-api-openapi.yml
- filename: arena-content-manager-api-openapi.yml
  format: yaml
  label: Arena Content Manager API
  slug: arena-content-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-content-manager-api-openapi.yml
- filename: arena-dashboard-users-api-openapi.yml
  format: yaml
  label: Arena Dashboard Users API
  slug: arena-dashboard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-dashboard-users-api-openapi.yml
- filename: arena-message-reports-api-openapi.yml
  format: yaml
  label: Arena Message Reports API
  slug: arena-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-message-reports-api-openapi.yml
- filename: arena-messages-api-openapi.yml
  format: yaml
  label: Arena Messages API
  slug: arena-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-messages-api-openapi.yml
- filename: arena-moderators-api-openapi.yml
  format: yaml
  label: Arena Moderators API
  slug: arena-moderators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-moderators-api-openapi.yml
- filename: arena-organizations-api-openapi.yml
  format: yaml
  label: Arena Organizations API
  slug: arena-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-organizations-api-openapi.yml
- filename: arena-poll-api-openapi.yml
  format: yaml
  label: Arena Poll API
  slug: arena-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-poll-api-openapi.yml
- filename: arena-posts-api-openapi.yml
  format: yaml
  label: Arena Posts API
  slug: arena-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-posts-api-openapi.yml
- filename: arena-profanities-api-openapi.yml
  format: yaml
  label: Arena Profanities API
  slug: arena-profanities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-profanities-api-openapi.yml
- filename: arena-public-api-openapi.yml
  format: yaml
  label: Arena Public API
  slug: arena-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-public-api-openapi.yml
- filename: arena-sites-api-openapi.yml
  format: yaml
  label: Arena Sites API
  slug: arena-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sites-api-openapi.yml
- filename: arena-sports-api-openapi.yml
  format: yaml
  label: Arena Sports API
  slug: arena-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-sports-api-openapi.yml
- filename: arena-stream-templates-api-openapi.yml
  format: yaml
  label: Arena Stream Templates API
  slug: arena-stream-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-stream-templates-api-openapi.yml
- filename: arena-tags-api-openapi.yml
  format: yaml
  label: Arena Tags API
  slug: arena-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-tags-api-openapi.yml
- filename: arena-users-api-openapi.yml
  format: yaml
  label: Arena Users API
  slug: arena-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena/openapi/arena-users-api-openapi.yml
consequence_counts:
  read: 40
  write: 49
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arena Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 89
overview: 'Arena exposes 89 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read and 49 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arena
provider_slug: arena
slug: arena-agentic-access
source_filename: arena-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/arena-customer-s-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    connected: 40\n    acting: 49\n  by_consequence:\n    read: 40\n    write: 49\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics/grouped/pageviews\n  method: get\n  operationId: AnalyticsController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogIdOrSlug}/posts\n  method: post\n  operationId: PostController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogIdOrSlug}/posts/polls\n  method: post\n  operationId: PostController_createPoll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogIdOrSlug}/posts/{id}\n  method: get\n  operationId: PostController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blogs/{blogIdOrSlug}/posts/{id}\n  method: put\n  operationId: PostController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogIdOrSlug}/posts/{id}\n  method: patch\n  operationId: PostController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{blogIdOrSlug}/posts/{id}\n  method: delete\n  operationId: PostController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blogs/{slugOrBlogId}/posts\n  method: get\n  operationId: get_blogs{slugOrBlogId}posts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channelId}/messages\n  method: post\n  operationId: MessageController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channelId}/messages\n  method: get\n  operationId: get_channels{channelId}messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channelId}/messages/{id}\n  method: get\n  operationId: MessageController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /channels/{channelId}/messages/{id}\n  method: delete\n  operationId: MessageController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channelId}/messages/{messageId}/reports\n  method: get\n  operationId: MessageReportController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channelId}/messages/{messageId}/reports\n  method: post\n  operationId: MessageReportController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /channels/{channelId}/messages/{messageId}/reports\n  method: delete\n  operationId: MessageReportController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channelId}/polls\n  method: post\n  operationId: PollController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channelId}/polls\n  method: get\n  operationId: PollController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channelId}/polls/{id}\n  method: get\n  operationId: PollController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/{channelId}/polls/{id}\n  method: put\n  operationId: PollController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /channels/{channelId}/polls/{id}\n  method: patch\n  operationId: PollController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /channels/{channelId}/polls/{id}\n  method: delete\n  operationId: PollController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chats/{chatId}/channels\n  method: post\n  operationId: ChannelController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chats/{chatId}/channels\n  method: get\n  operationId: ChannelController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /chats/{chatId}/channels/{id}\n  method: get\n  operationId: ChannelController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chats/{chatId}/channels/{id}\n  method: put\n  operationId: ChannelController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chats/{chatId}/channels/{id}\n  method: patch\n  operationId: ChannelController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /chats/{chatId}/channels/{id}\n  method: delete\n  operationId: ChannelController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/tokens\n  method: get\n  operationId: TokenController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/tokens\n  method: post\n  operationId: TokenController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/tokens/{id}\n  method: delete\n\
  \  operationId: TokenController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations\n  method: get\n  operationId: OrganizationController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: post\n  operationId: OrganizationController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{id}\n  method: get\n  operationId: OrganizationController_findOne\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{id}\n  method: put\n  operationId: OrganizationController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{id}\n  method: delete\n  operationId: OrganizationController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/sites\n  method: post\n  operationId: SiteController_create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/sites\n  method: get\n  operationId: SiteController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/sites/{id}\n  method: get\n  operationId: findOneSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/sites/{id}\n  method: put\n  operationId: SiteController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/sites/{id}\n  method: patch\n  operationId: SiteController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/sites/{id}\n  method: delete\n  operationId: SiteController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/blogs/{blogIdOrSlug}/posts\n  method: get\n  operationId: PublicController_findAllPosts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/blogs/{blogIdOrSlug}/posts/{id}\n  method: get\n  operationId: PublicController_findOnePost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/actions\n  method: get\n  operationId: ActionController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/actions\n  method: post\n  operationId: ActionController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sites/{siteId}/actions/{id}\n  method: get\n  operationId: ActionController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/bans\n  method: post\n  operationId: BanController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/bans\n  method: get\n  operationId: BanController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/bans/{id}\n  method: get\n  operationId: BanController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/bans/{id}\n  method: delete\n  operationId: BanController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/blogs\n  method: post\n  operationId: BlogController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/blogs\n  method: get\n  operationId: BlogController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /sites/{siteId}/blogs/{idOrSlug}\n  method: get\n  operationId: BlogController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/blogs/{idOrSlug}\n  method: put\n  operationId: BlogController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/blogs/{idOrSlug}\n  method: delete\n  operationId: BlogController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sites/{siteId}/blogs/{idOrSlug}/lineup\n  method: get\n  operationId: BlogController_findLineup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/chats\n  method: post\n  operationId: ChatController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/chats\n  method: get\n  operationId: ChatController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/chats/{id}\n  method: get\n  operationId: ChatController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/chats/{id}\n  method: put\n  operationId: ChatController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/chats/{id}\n  method: patch\n  operationId: ChatController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/chats/{id}\n  method: delete\n  operationId: ChatController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/comments/count\n  method: get\n  operationId: get_sites{siteId}thread-profiles{threadProfileId}threads{threadId}commentscount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/commerce-ais/{commerceAiId}/analytics\n  method: get\n  operationId: CommerceAiController_getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/content-manager/files\n  method: post\n  operationId: ContentManagerController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/dashboard-users\n  method: get\n  operationId: DashboardUserController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/moderators\n  method: post\n  operationId: ModeratorController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/moderators\n  method: get\n  operationId: ModeratorController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /sites/{siteId}/moderators/{id}\n  method: get\n  operationId: ModeratorController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/moderators/{id}\n  method: patch\n  operationId: ModeratorController_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/moderators/{id}\n  method: put\n  operationId: ModeratorController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sites/{siteId}/moderators/{id}\n  method: delete\n  operationId: ModeratorController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/profanities\n  method: get\n  operationId: ProfanityController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/profanities/{language}\n  method: post\n  operationId: ProfanityController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /sites/{siteId}/profanities/{language}\n  method: get\n  operationId: ProfanityController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/profanities/{language}\n  method: delete\n  operationId: ProfanityController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/stream-templates\n  method: post\n  operationId: StreamTemplateController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /sites/{siteId}/stream-templates\n  method: get\n  operationId: StreamTemplateController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/stream-templates/{id}\n  method: put\n  operationId: StreamTemplateController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/stream-templates/{id}\n  method: get\n  operationId: StreamTemplateController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/stream-templates/{id}\n  method: delete\n  operationId: StreamTemplateController_deleteOne\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/stream-templates/{id}/blogs\n  method: post\n  operationId: StreamTemplateController_createBlogStreamsFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/tags\n  method: get\n  operationId: TagController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/users\n  method: post\n  operationId: UserController_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sites/{siteId}/users\n  method: get\n  operationId: UserController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/users/{id}\n  method: get\n  operationId: UserController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sites/{siteId}/users/{id}\n  method: patch\n  operationId: UserController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sports\n  method: get\n  operationId: SportController_findAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sports/{sportId}/tournaments\n  method: get\n  operationId: SportController_findAllTournaments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arena/agentic-access/arena-agentic-access.yml
summary_line: 89 operations · 49 acting
tags:
- Company
- Developer Tools
- Audience Engagement
- Live Chat
- Live Blog
- Comments
- Community
- Real-Time
- Moderation
- Media
---
