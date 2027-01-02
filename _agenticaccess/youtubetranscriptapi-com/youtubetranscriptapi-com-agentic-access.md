---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: youtubetranscriptapi-com-account-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Account API
  slug: youtubetranscriptapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-account-api-openapi.yml
- filename: youtubetranscriptapi-com-channels-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Channels API
  slug: youtubetranscriptapi-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-channels-api-openapi.yml
- filename: youtubetranscriptapi-com-playlists-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Playlists API
  slug: youtubetranscriptapi-com-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-playlists-api-openapi.yml
- filename: youtubetranscriptapi-com-search-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Search API
  slug: youtubetranscriptapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-search-api-openapi.yml
- filename: youtubetranscriptapi-com-transcripts-api-openapi.yml
  format: yaml
  label: YouTube Transcript API Transcripts API
  slug: youtubetranscriptapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youtubetranscriptapi-com/openapi/youtubetranscriptapi-com-transcripts-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: YouTube Transcript API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'YouTube Transcript API exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: YouTube Transcript API
provider_slug: youtubetranscriptapi-com
slug: youtubetranscriptapi-com-agentic-access
source_filename: youtubetranscriptapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/youtubetranscriptapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /youtube/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/search\n  method: get\n  operationId: searchYouTube\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/channel/search\n  method: get\n \
  \ operationId: searchChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/channel/videos\n  method: get\n  operationId: listChannelVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/channel/latest\n  method: get\n  operationId: getLatestVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/playlist/videos\n  method: get\n  operationId: listPlaylistVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /youtube/channel/resolve\n  method: get\n  operationId: resolveChannel\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/whoami\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/youtubetranscriptapi-com/agentic-access/youtubetranscriptapi-com-agentic-access.yml
summary_line: 8 operations
tags:
- YouTube
- Transcripts
- MCP
- Artificial Intelligence
---
