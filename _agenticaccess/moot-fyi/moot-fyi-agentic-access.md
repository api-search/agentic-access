---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 28
api_specs:
- filename: moot-fyi-accounts-api-openapi.yml
  format: yaml
  label: Moot Accounts API
  slug: moot-fyi-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-accounts-api-openapi.yml
- filename: moot-fyi-communities-api-openapi.yml
  format: yaml
  label: Moot Communities API
  slug: moot-fyi-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-communities-api-openapi.yml
- filename: moot-fyi-exports-api-openapi.yml
  format: yaml
  label: Moot Exports API
  slug: moot-fyi-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-exports-api-openapi.yml
- filename: moot-fyi-extension-api-openapi.yml
  format: yaml
  label: Moot Extension API
  slug: moot-fyi-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-extension-api-openapi.yml
- filename: moot-fyi-feeds-communities-api-openapi.yml
  format: yaml
  label: Moot Feeds & communities API
  slug: moot-fyi-feeds-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-feeds-communities-api-openapi.yml
- filename: moot-fyi-following-api-openapi.yml
  format: yaml
  label: Moot Following API
  slug: moot-fyi-following-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-following-api-openapi.yml
- filename: moot-fyi-imports-api-openapi.yml
  format: yaml
  label: Moot Imports API
  slug: moot-fyi-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-imports-api-openapi.yml
- filename: moot-fyi-media-api-openapi.yml
  format: yaml
  label: Moot Media API
  slug: moot-fyi-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-media-api-openapi.yml
- filename: moot-fyi-native-api-openapi.yml
  format: yaml
  label: Moot Native API
  slug: moot-fyi-native-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-native-api-openapi.yml
- filename: moot-fyi-posts-api-openapi.yml
  format: yaml
  label: Moot Posts API
  slug: moot-fyi-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-posts-api-openapi.yml
- filename: moot-fyi-publishing-api-openapi.yml
  format: yaml
  label: Moot Publishing API
  slug: moot-fyi-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-publishing-api-openapi.yml
- filename: moot-fyi-status-api-openapi.yml
  format: yaml
  label: Moot Status API
  slug: moot-fyi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moot-fyi/openapi/moot-fyi-status-api-openapi.yml
consequence_counts:
  read: 28
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Moot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Moot exposes 41 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moot
provider_slug: moot-fyi
slug: moot-fyi-agentic-access
source_filename: moot-fyi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/moot-fyi-feeds-openapi.yml, openapi/moot-fyi-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 28\n    acting: 13\n  by_consequence:\n    read: 28\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /community-directory\n  method: get\n  operationId: communityDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /following-feed\n  method: get\n  operationId: followingFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /community-feed\n  method: get\n  operationId: communityFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /votes\n  method: post\n  operationId: communityVote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /native-page\n  method: get\n  operationId: nativePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /native-actions\n  method: post\n  operationId: nativeAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-up/email\n  method: post\n  operationId: signUpEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /presence\n  method: get\n  operationId: readCommunityPresence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit-subscribers\n  method: get\n  operationId: readRedditSubscribers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extension/publications\n  method: post\n  operationId: registerSourcePublication\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/publications\n  method: get\n  operationId: getPostPublications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extension/posts/{id}\n  method: get\n  operationId: getExtensionPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extension/comments/{id}\n  method: get\n  operationId: getExtensionComment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extension/posts/{id}/media/{index}\n  method: get\n\
  \  operationId: getExtensionPostMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /state\n  method: get\n  operationId: readState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed\n  method: get\n  operationId: readFeedPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /actions\n  method: post\n  operationId: performAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest\n  method: post\n  operationId: importActivity\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quote\n  method: get\n  operationId: quotePublishing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs\n  method: get\n  operationId: searchCommunityGifs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs\n  method: post\n  operationId: shareCommunityGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /gifs/search\n  method: get\n  operationId: searchGifsSo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs/commons\n  method: get\n  operationId: discoverCommonsGifs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs/import\n  method: post\n  operationId: importCommonsGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gifs/{gifId}\n  method: get\n  operationId: readCommunityGif\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /gifs/{gifId}/media\n  method: get\n  operationId: readCommunityGifMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gifs/{gifId}/favorite\n  method: post\n  operationId: favoriteCommunityGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gifs/{gifId}/use\n  method: post\n  operationId: useCommunityGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gifs/{gifId}/remove\n\
  \  method: post\n  operationId: removeCommunityGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gifs/{gifId}/restore\n  method: post\n  operationId: restoreCommunityGif\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /link-preview/draft\n  method: get\n  operationId: readDraftLinkPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link-preview/draft/image\n  method: get\n  operationId: readDraftLinkPreviewImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link-preview/comments/{id}\n  method: get\n  operationId: readCommentLinkPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link-preview/comments/{id}/image\n  method: get\n  operationId: readCommentLinkPreviewImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link-preview/{id}\n\
  \  method: get\n  operationId: readLinkPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link-preview/{id}/image\n  method: get\n  operationId: readLinkPreviewImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/{key}\n  method: get\n  operationId: readMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}\n  method: get\n  operationId: downloadExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /site-slogan\n  method: get\n  operationId: siteSlogan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/moot-fyi/agentic-access/moot-fyi-agentic-access.yml
summary_line: 41 operations · 13 acting
tags:
- Company
- Social Media
- Aggregation
- Cross-Posting
- Community
- Discussions
- AI Agents
- MCP
---
