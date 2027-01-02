---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: fastsaver-io-account-api-openapi.yml
  format: yaml
  label: FastSaver Account API
  slug: fastsaver-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-account-api-openapi.yml
- filename: fastsaver-io-core-api-openapi.yml
  format: yaml
  label: FastSaver Core API
  slug: fastsaver-io-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-core-api-openapi.yml
- filename: fastsaver-io-shazam-api-openapi.yml
  format: yaml
  label: FastSaver Shazam API
  slug: fastsaver-io-shazam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-shazam-api-openapi.yml
- filename: fastsaver-io-youtube-api-openapi.yml
  format: yaml
  label: FastSaver YouTube API
  slug: fastsaver-io-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastsaver-io/openapi/fastsaver-io-youtube-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FastSaver Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'FastSaver exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FastSaver
provider_slug: fastsaver-io
slug: fastsaver-io-agentic-access
source_filename: fastsaver-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fastsaver-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 5\n    acting: 3\n  by_consequence:\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fetch\n  method: get\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/youtube/info\n  method: get\n  operationId: youtube_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/youtube/search\n  method: get\n  operationId:\
  \ youtube_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/youtube/download\n  method: post\n  operationId: youtube_download\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/youtube/audio/tg-bot\n  method: post\n  operationId: youtube_audio_tg_bot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/shazam/top\n  method: get\n  operationId: shazam_top\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shazam/identify\n  method: post\n  operationId: shazam_identify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/balance\n  method: get\n  operationId: balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fastsaver-io/agentic-access/fastsaver-io-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Media Download
- Social Media
- YouTube
- Instagram
- TikTok
- Video
- MCP
- Music Recognition
---
