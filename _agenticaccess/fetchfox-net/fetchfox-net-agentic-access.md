---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 18
api_specs:
- filename: fetchfox-net-account-api-openapi.yml
  format: yaml
  label: fetchfox-net Account API
  slug: fetchfox-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-account-api-openapi.yml
- filename: fetchfox-net-bulk-api-openapi.yml
  format: yaml
  label: fetchfox-net Bulk API
  slug: fetchfox-net-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-bulk-api-openapi.yml
- filename: fetchfox-net-facebook-api-openapi.yml
  format: yaml
  label: fetchfox-net Facebook API
  slug: fetchfox-net-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-facebook-api-openapi.yml
- filename: fetchfox-net-instagram-api-openapi.yml
  format: yaml
  label: fetchfox-net Instagram API
  slug: fetchfox-net-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-instagram-api-openapi.yml
- filename: fetchfox-net-status-api-openapi.yml
  format: yaml
  label: fetchfox-net Status API
  slug: fetchfox-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-status-api-openapi.yml
- filename: fetchfox-net-tiktok-api-openapi.yml
  format: yaml
  label: fetchfox-net Tiktok API
  slug: fetchfox-net-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-tiktok-api-openapi.yml
- filename: fetchfox-net-youtube-api-openapi.yml
  format: yaml
  label: fetchfox-net YouTube API
  slug: fetchfox-net-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-youtube-api-openapi.yml
consequence_counts:
  read: 18
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: fetchfox-net Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'fetchfox-net exposes 35 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: fetchfox-net
provider_slug: fetchfox-net
slug: fetchfox-net-agentic-access
source_filename: fetchfox-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: generated\nsource: openapi/fetchfox-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 18\n    acting: 17\n  by_consequence:\n    read: 18\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /facebook/comments\n  method: get\n  operationId: getFacebookComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facebook/comments\n  method: post\n  operationId: postFacebookComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/stats\n  method: get\n  operationId: getInstagramStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instagram/stats\n  method: post\n  operationId: postInstagramStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/channel-stats\n  method: get\n  operationId: getInstagramChannelStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instagram/channel-stats\n  method: post\n  operationId: postInstagramChannelStats\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/comments\n  method: get\n  operationId: getInstagramComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instagram/comments\n  method: post\n  operationId: postInstagramComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/channel-posts\n  method: get\n  operationId: getInstagramChannelPosts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instagram/channel-posts\n  method: post\n  operationId: postInstagramChannelPosts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/channel-reels\n  method: get\n  operationId: getInstagramChannelReels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /instagram/channel-reels\n  method: post\n  operationId: postInstagramChannelReels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/stats\n  method: get\n  operationId: getTiktokStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiktok/stats\n  method: post\n  operationId: postTiktokStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/comments\n  method: get\n  operationId: getTiktokComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiktok/comments\n  method: post\n  operationId: postTiktokComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/channel-videos\n  method: get\n  operationId: getTiktokChannelVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiktok/channel-videos\n  method: post\n  operationId: postTiktokChannelVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/search\n  method: get\n  operationId: getTiktokSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /tiktok/search\n  method: post\n  operationId: postTiktokSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/transcript\n  method: get\n  operationId: getYoutubeTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/transcript\n  method: post\n  operationId: postYoutubeTranscript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/stats\n  method: get\n  operationId:\
  \ getYoutubeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/stats\n  method: post\n  operationId: postYoutubeStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/comments\n  method: get\n  operationId: getYoutubeComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/comments\n  method: post\n  operationId: postYoutubeComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/channel-stats\n  method: get\n  operationId: getYoutubeChannelStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/channel-stats\n  method: post\n  operationId: postYoutubeChannelStats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/search\n  method: get\n  operationId: getYoutubeSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/search\n  method: post\n  operationId: postYoutubeSearch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/videos\n  method: get\n  operationId: getYoutubeVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/videos\n  method: post\n  operationId: postYoutubeVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /youtube/transcript/bulk\n  method: post\n  operationId: postYoutubeTranscriptBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fetchfox-net/agentic-access/fetchfox-net-agentic-access.yml
summary_line: 35 operations · 17 acting
tags:
- Social Data
- Media
- YouTube
- Instagram
- TikTok
---
