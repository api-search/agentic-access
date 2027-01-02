---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: shortsmonkey-com-auth-api-openapi.yml
  format: yaml
  label: ShortsMonkey Auth API
  slug: shortsmonkey-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-auth-api-openapi.yml
- filename: shortsmonkey-com-credits-api-openapi.yml
  format: yaml
  label: ShortsMonkey Credits API
  slug: shortsmonkey-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-credits-api-openapi.yml
- filename: shortsmonkey-com-rankings-api-openapi.yml
  format: yaml
  label: ShortsMonkey Rankings API
  slug: shortsmonkey-com-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-rankings-api-openapi.yml
- filename: shortsmonkey-com-videos-api-openapi.yml
  format: yaml
  label: ShortsMonkey Videos API
  slug: shortsmonkey-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsmonkey-com/openapi/shortsmonkey-com-videos-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ShortsMonkey Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'ShortsMonkey exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ShortsMonkey
provider_slug: shortsmonkey-com
slug: shortsmonkey-com-agentic-access
source_filename: shortsmonkey-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shortsmonkey-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/verify\n  method: get\n  operationId: verifyApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId: getCreditBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/costs\n  method: get\n  operationId: getOperationCosts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rankings/chinese-low-subscriber-long-videos\n  method: get\n  operationId: getChineseLowSubscriberLongVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rankings/hot-today\n  method: get\n  operationId: getHotToday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/outliers/search\n  method: post\n  operationId: searchOutlierVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{video_id}\n  method: get\n  operationId: getVideoDetail\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shortsmonkey-com/agentic-access/shortsmonkey-com-agentic-access.yml
summary_line: 7 operations
tags:
- Video Analytics
- YouTube
- Shorts
- Marketing
- Content Creation
---
