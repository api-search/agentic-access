---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 34
api_specs:
- filename: influship-com-creator-emails-api-openapi.yml
  format: yaml
  label: Influship Creator Emails API
  slug: influship-com-creator-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-creator-emails-api-openapi.yml
- filename: influship-com-creators-api-openapi.yml
  format: yaml
  label: Influship Creators API
  slug: influship-com-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-creators-api-openapi.yml
- filename: influship-com-live-scraping-api-openapi.yml
  format: yaml
  label: Influship Live Scraping API
  slug: influship-com-live-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-live-scraping-api-openapi.yml
- filename: influship-com-posts-api-openapi.yml
  format: yaml
  label: Influship Posts API
  slug: influship-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-posts-api-openapi.yml
- filename: influship-com-profiles-api-openapi.yml
  format: yaml
  label: Influship Profiles API
  slug: influship-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-profiles-api-openapi.yml
- filename: influship-com-ready-api-openapi.yml
  format: yaml
  label: Influship Ready API
  slug: influship-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-ready-api-openapi.yml
- filename: influship-com-search-api-openapi.yml
  format: yaml
  label: Influship Search API
  slug: influship-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-search-api-openapi.yml
- filename: influship-com-shortlists-api-openapi.yml
  format: yaml
  label: Influship Shortlists API
  slug: influship-com-shortlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influship-com/openapi/influship-com-shortlists-api-openapi.yml
consequence_counts:
  read: 34
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Influship Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Influship exposes 42 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Influship
provider_slug: influship-com
slug: influship-com-agentic-access
source_filename: influship-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/influship-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 34\n    acting: 8\n  by_consequence:\n    read: 34\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /ready\n  method: get\n  operationId: readinessCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/autocomplete\n  method: get\n  operationId: autocompleteCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/ingest\n\
  \  method: post\n  operationId: ingestCreator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/creators/{id}\n  method: get\n  operationId: getCreatorById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/lookalike\n  method: post\n  operationId: findLookalikeCreators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/creators/match\n  method: post\n  operationId: matchCreators\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shortlists/{id}/delete\n  method: post\n  operationId: deleteShortlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shortlists\n  method: get\n  operationId: listShortlists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shortlists\n  method: post\n  operationId: saveShortlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shortlists/{id}\n  method: get\n  operationId: getShortlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creator-emails/lookup\n  method: post\n  operationId: lookupCreatorEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/{id}/feedback\n  method: post\n  operationId: submitSearchFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: searchCreators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/{id}\n  method: get\n  operationId: getSearchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{platform}/{username}\n  method: get\n  operationId: getProfileByPlatformUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/lookup\n  method: post\n  operationId:\
  \ lookupProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: get\n  operationId: getPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/instagram/profile/{username}\n  method: get\n  operationId: getLiveInstagramProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/instagram/post/{shortcode}\n  method: get\n  operationId: getLiveInstagramPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/instagram/posts\n  method: post\n  operationId: getLiveInstagramPosts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/instagram/transcript/{shortcode}\n  method: get\n  operationId: getLiveInstagramTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/instagram/transcripts\n  method: post\n  operationId: getLiveInstagramTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/channel/{handle}\n  method: get\n  operationId: getLiveYouTubeChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/video/{video_id}\n  method: get\n  operationId: getLiveYouTubeVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/transcript/{video_id}\n  method: get\n  operationId: getLiveYouTubeTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/channel-transcripts/{handle}\n  method: get\n  operationId: getLiveYouTubeChannelTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/search\n  method: get\n  operationId: searchYouTube\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/youtube/typeahead\n  method: get\n  operationId: getYouTubeTypeahead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/raw/tiktok/videos\n  method: post\n  operationId: getLiveTikTokVideoBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/video/transcripts\n  method: post\n  operationId: getLiveTikTokTranscriptBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/profile/{username}\n  method: get\n  operationId: getLiveTikTokProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/profile/{username}/videos\n  method: get\n  operationId: listLiveTikTokProfileVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/raw/tiktok/video\n  method: get\n  operationId: getLiveTikTokVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/video/comments\n  method: get\n  operationId: listLiveTikTokVideoComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/video/comment/replies\n  method: get\n  operationId: listLiveTikTokCommentReplies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/video/captions\n  method: get\n  operationId: getLiveTikTokVideoCaptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/music\n  method:\
  \ get\n  operationId: getLiveTikTokMusic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/search/users\n  method: get\n  operationId: searchLiveTikTokUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/search/videos\n  method: get\n  operationId: searchLiveTikTokVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/hashtag/videos\n  method: get\n  operationId: getLiveTikTokHashtagVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/music/videos\n  method: get\n  operationId: getLiveTikTokMusicVideos\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/raw/tiktok/video/transcript\n  method: get\n  operationId: getLiveTikTokVideoTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/influship-com/agentic-access/influship-com-agentic-access.yml
summary_line: 42 operations · 8 acting
tags:
- Artificial Intelligence
- Influencer Marketing
- Creator Search
- Data Analytics
- Marketing
---
