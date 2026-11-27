---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 28
api_specs:
- filename: api-video-videos-api-openapi.yml
  format: yaml
  label: API.Video Videos API
  slug: api-video-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-videos-api-openapi.yml
- filename: api-video-advanced-authentication-api-openapi.yml
  format: yaml
  label: API.Video Advanced authentication API
  slug: api-video-advanced-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-advanced-authentication-api-openapi.yml
- filename: api-video-analytics-api-openapi.yml
  format: yaml
  label: API.Video Analytics API
  slug: api-video-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-analytics-api-openapi.yml
- filename: api-video-captions-api-openapi.yml
  format: yaml
  label: API.Video Captions API
  slug: api-video-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-captions-api-openapi.yml
- filename: api-video-chapters-api-openapi.yml
  format: yaml
  label: API.Video Chapters API
  slug: api-video-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-chapters-api-openapi.yml
- filename: api-video-live-streams-api-openapi.yml
  format: yaml
  label: API.Video Live Streams API
  slug: api-video-live-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-live-streams-api-openapi.yml
- filename: api-video-player-themes-api-openapi.yml
  format: yaml
  label: API.Video Player Themes API
  slug: api-video-player-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-player-themes-api-openapi.yml
- filename: api-video-summaries-api-openapi.yml
  format: yaml
  label: API.Video Summaries API
  slug: api-video-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-summaries-api-openapi.yml
- filename: api-video-tags-api-openapi.yml
  format: yaml
  label: API.Video Tags API
  slug: api-video-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-tags-api-openapi.yml
- filename: api-video-upload-tokens-api-openapi.yml
  format: yaml
  label: API.Video Upload Tokens API
  slug: api-video-upload-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-upload-tokens-api-openapi.yml
- filename: api-video-watermarks-api-openapi.yml
  format: yaml
  label: API.Video Watermarks API
  slug: api-video-watermarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-watermarks-api-openapi.yml
- filename: api-video-webhooks-api-openapi.yml
  format: yaml
  label: API.Video Webhooks API
  slug: api-video-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-video/openapi/api-video-webhooks-api-openapi.yml
consequence_counts:
  read: 28
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: API.Video Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 70
overview: 'API.Video exposes 70 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 42 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: API.Video
provider_slug: api-video
slug: api-video-agentic-access
source_filename: api-video-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/api-video-advanced-authentication-api-openapi.yml, openapi/api-video-analytics-api-openapi.yml,\n  openapi/api-video-captions-api-openapi.yml, openapi/api-video-chapters-api-openapi.yml, openapi/api-video-live-streams-api-openapi.yml,\n  openapi/api-video-player-themes-api-openapi.yml, openapi/api-video-summaries-api-openapi.yml,\n  openapi/api-video-tags-api-openapi.yml, openapi/api-video-upload-tokens-api-openapi.yml, openapi/api-video-videos-api-openapi.yml,\n  openapi/api-video-watermarks-api-openapi.yml, openapi/api-video-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    acting: 42\n    connected: 28\n  by_consequence:\n    write:\
  \ 42\n    read: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/api-key\n  method: post\n  operationId: POST_auth-api-key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/refresh\n  method: post\n  operationId: POST_auth-refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/metrics/{metric}/{aggregation}\n  method: get\n  operationId: GET_aggregated-metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /data/buckets/{metric}/{breakdown}\n  method: get\n  operationId: GET_metrics-breakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/timeseries/{metric}\n  method: get\n  operationId: GET_metrics-over-time\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{videoId}/captions/{language}\n  method: get\n  operationId: GET_videos-videoId-captions-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{videoId}/captions/{language}\n  method: post\n  operationId: POST_videos-videoId-captions-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/captions/{language}\n  method: delete\n  operationId: DELETE_videos-videoId-captions-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/captions/{language}\n  method: patch\n  operationId: PATCH_videos-videoId-captions-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/captions\n  method: get\n  operationId: GET_videos-videoId-captions\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{videoId}/chapters/{language}\n  method: get\n  operationId: GET_videos-videoId-chapters-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{videoId}/chapters/{language}\n  method: post\n  operationId: POST_videos-videoId-chapters-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/chapters/{language}\n  method: delete\n  operationId: DELETE_videos-videoId-chapters-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/chapters\n  method: get\n  operationId: GET_videos-videoId-chapters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live-streams\n  method: get\n  operationId: GET_live-streams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live-streams\n  method: post\n  operationId: POST_live-streams\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /live-streams/{liveStreamId}\n  method: get\n  operationId: GET_live-streams-liveStreamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live-streams/{liveStreamId}\n  method: delete\n  operationId: DELETE_live-streams-liveStreamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live-streams/{liveStreamId}\n  method: patch\n  operationId: PATCH_live-streams-liveStreamId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /live-streams/{liveStreamId}/thumbnail\n  method: post\n  operationId: POST_live-streams-liveStreamId-thumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live-streams/{liveStreamId}/thumbnail\n  method: delete\n  operationId: DELETE_live-streams-liveStreamId-thumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live-streams/{liveStreamId}/complete\n  method: put\n  operationId: PUT_live-streams-liveStreamId-complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /players\n  method: get\n  operationId: GET_players\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players\n  method: post\n  operationId: POST_players\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /players/{playerId}\n  method: get\n  operationId: GET_players-playerId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /players/{playerId}\n \
  \ method: delete\n  operationId: DELETE_players-playerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /players/{playerId}\n  method: patch\n  operationId: PATCH_players-playerId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /players/{playerId}/logo\n  method: post\n  operationId: POST_players-playerId-logo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /players/{playerId}/logo\n  method: delete\n  operationId: DELETE_players-playerId-logo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summaries\n  method: post\n  operationId: POST_summaries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summaries\n  method: get\n  operationId: GET_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /summaries/{summaryId}\n\
  \  method: delete\n  operationId: DELETE_summaries-summaryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summaries/{summaryId}/source\n  method: get\n  operationId: GET_summaries-summaryId-source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /summaries/{summaryId}/source\n  method: patch\n  operationId: PATCH_summaries-summaryId-source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n \
  \ operationId: LIST-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload-tokens\n  method: get\n  operationId: GET_upload-tokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload-tokens\n  method: post\n  operationId: POST_upload-tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload-tokens/{uploadToken}\n  method: get\n  operationId: GET_upload-tokens-uploadToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload-tokens/{uploadToken}\n\
  \  method: delete\n  operationId: DELETE_upload-tokens-uploadToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: get\n  operationId: LIST-videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: post\n  operationId: POST-video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/source\n  method: post\n  operationId: POST_videos-videoId-source\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/thumbnail\n  method: post\n  operationId: POST_videos-videoId-thumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/thumbnail\n  method: patch\n  operationId: PATCH_videos-videoId-thumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /videos/{videoId}\n  method: get\n  operationId: GET-video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{videoId}\n  method: delete\n  operationId: DELETE-video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}\n  method: patch\n  operationId: PATCH-video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discarded/videos\n  method: get\n  operationId: LIST-discarded-videos\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discarded/videos/{videoId}\n  method: get\n  operationId: GET-discarded-video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discarded/videos/{videoId}\n  method: patch\n  operationId: PATCH-discarded-video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{videoId}/status\n  method: get\n  operationId: GET-video-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload\n  method:\
  \ post\n  operationId: POST_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/upload\n  method: post\n  operationId: uploadVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/thumbnail\n  method: post\n  operationId: uploadThumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /videos/thumbnail\n  method: patch\n  operationId: updateThumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{id}\n  method: delete\n  operationId: deleteVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}\n  method: patch\n  operationId: updateVideo\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/discarded\n  method: get\n  operationId: listDiscardedVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/discarded/{id}\n  method: get\n  operationId: getDiscardedVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/discarded/{id}\n  method: patch\n  operationId: updateDiscardedVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{id}/status\n  method: get\n  operationId: getVideoStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/upload-token\n  method: post\n  operationId: createUploadToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watermarks\n  method: post\n  operationId: POST_watermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /watermarks\n  method: get\n  operationId: LIST-watermarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watermarks/{watermarkId}\n  method: delete\n  operationId: DELETE_watermark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: LIST-webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: POST-webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: get\n  operationId: GET-Webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: DELETE-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/api-video/agentic-access/api-video-agentic-access.yml
summary_line: 70 operations · 42 acting
tags:
- Artificial Intelligence
- Analytics
- CDN
- Encoding
- Live Streaming
- Transcription
- Video
- Video-on-Demand
---
