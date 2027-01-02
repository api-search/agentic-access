---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: shortvidapi-com-comments-api-openapi.yml
  format: yaml
  label: ShortVid API Comments API
  slug: shortvidapi-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-comments-api-openapi.yml
- filename: shortvidapi-com-commercial-ads-api-openapi.yml
  format: yaml
  label: ShortVid API Commercial Ads API
  slug: shortvidapi-com-commercial-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-commercial-ads-api-openapi.yml
- filename: shortvidapi-com-creator-monetization-api-openapi.yml
  format: yaml
  label: ShortVid API Creator Monetization API
  slug: shortvidapi-com-creator-monetization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-creator-monetization-api-openapi.yml
- filename: shortvidapi-com-followers-api-openapi.yml
  format: yaml
  label: ShortVid API Followers API
  slug: shortvidapi-com-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-followers-api-openapi.yml
- filename: shortvidapi-com-hashtags-api-openapi.yml
  format: yaml
  label: ShortVid API Hashtags API
  slug: shortvidapi-com-hashtags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-hashtags-api-openapi.yml
- filename: shortvidapi-com-instagram-api-openapi.yml
  format: yaml
  label: ShortVid API Instagram API
  slug: shortvidapi-com-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-instagram-api-openapi.yml
- filename: shortvidapi-com-meta-facebook-ads-api-openapi.yml
  format: yaml
  label: ShortVid API Meta / Facebook Ads API
  slug: shortvidapi-com-meta-facebook-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-meta-facebook-ads-api-openapi.yml
- filename: shortvidapi-com-music-api-openapi.yml
  format: yaml
  label: ShortVid API Music API
  slug: shortvidapi-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-music-api-openapi.yml
- filename: shortvidapi-com-trending-api-openapi.yml
  format: yaml
  label: ShortVid API Trending API
  slug: shortvidapi-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-trending-api-openapi.yml
- filename: shortvidapi-com-users-api-openapi.yml
  format: yaml
  label: ShortVid API Users API
  slug: shortvidapi-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-users-api-openapi.yml
- filename: shortvidapi-com-videos-api-openapi.yml
  format: yaml
  label: ShortVid API Videos API
  slug: shortvidapi-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-videos-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ShortVid API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'ShortVid API exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ShortVid API
provider_slug: shortvidapi-com
slug: shortvidapi-com-agentic-access
source_filename: shortvidapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/shortvidapi-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/video/detail\n  method: get\n  operationId: v1_video_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video/search\n  method: get\n  operationId: v1_video_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/info\n  method: get\n  operationId: v1_user_info\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/posts\n  method: get\n  operationId: v1_user_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/search\n  method: get\n  operationId: v1_user_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/followers\n  method: get\n  operationId: v1_user_followers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user/following\n  method: get\n  operationId: v1_user_following\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/comment/list\n  method: get\n  operationId: v1_comment_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/comment/reply\n  method: get\n  operationId: v1_comment_reply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/challenge/info\n  method: get\n  operationId: v1_challenge_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/challenge/posts\n  method: get\n  operationId: v1_challenge_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/music/info\n  method: get\n  operationId: v1_music_info\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/music/posts\n  method: get\n  operationId: v1_music_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/list\n  method: get\n  operationId: v1_feed_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads/top/ads\n  method: get\n  operationId: v1_ads_top_ads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads/top/ads/detail\n  method: get\n  operationId: v1_ads_top_ads_detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/instagram/profile\n  method: get\n  operationId: v1_instagram_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instagram/reels\n  method: get\n  operationId: v1_instagram_reels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instagram/post\n  method: get\n  operationId: v1_instagram_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instagram/comments\n  method: get\n  operationId: v1_instagram_comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facebook/ads/search\n  method: get\n  operationId: v1_facebook_ads_search\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tiktok/user/info\n  method: get\n  operationId: v1_tiktok_user_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creator/link-in-bio\n  method: get\n  operationId: v1_creator_link_in_bio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creator/unwrap-link\n  method: get\n  operationId: v1_creator_unwrap_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ads/keyframes\n  method: get\n  operationId: getAdsKeyframes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/instagram/search\n  method: get\n  operationId: v1_instagram_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shortvidapi-com/agentic-access/shortvidapi-com-agentic-access.yml
summary_line: 26 operations
tags:
- Company
- TikTok
- Instagram
- Short-Form Video
- Social Media Data
- Ad Intelligence
- MCP
- x402
- Creator Economy
---
