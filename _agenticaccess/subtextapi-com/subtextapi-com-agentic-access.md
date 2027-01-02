---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 12
api_specs:
- filename: subtextapi-com-account-api-openapi.yml
  format: yaml
  label: Subtext Account API
  slug: subtextapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-account-api-openapi.yml
- filename: subtextapi-com-batch-api-openapi.yml
  format: yaml
  label: Subtext Batch API
  slug: subtextapi-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-batch-api-openapi.yml
- filename: subtextapi-com-comments-api-openapi.yml
  format: yaml
  label: Subtext Comments API
  slug: subtextapi-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-comments-api-openapi.yml
- filename: subtextapi-com-device-login-api-openapi.yml
  format: yaml
  label: Subtext Device login API
  slug: subtextapi-com-device-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-device-login-api-openapi.yml
- filename: subtextapi-com-discovery-api-openapi.yml
  format: yaml
  label: Subtext Discovery API
  slug: subtextapi-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-discovery-api-openapi.yml
- filename: subtextapi-com-sign-up-for-agents-api-openapi.yml
  format: yaml
  label: Subtext Sign-up for agents API
  slug: subtextapi-com-sign-up-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-sign-up-for-agents-api-openapi.yml
- filename: subtextapi-com-social-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Social Transcripts API
  slug: subtextapi-com-social-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-social-transcripts-api-openapi.yml
- filename: subtextapi-com-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Transcripts API
  slug: subtextapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-transcripts-api-openapi.yml
consequence_counts:
  physical: 2
  read: 12
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Subtext Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/signup/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/x402/topup
operation_count: 18
overview: 'Subtext exposes 18 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Subtext
provider_slug: subtextapi-com
slug: subtextapi-com-agentic-access
source_filename: subtextapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/subtextapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 12\n    acting: 6\n  by_consequence:\n    read: 12\n    physical: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/languages\n  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n\
  \  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/comments\n  method: get\n  operationId: getComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/x402/topup\n  method: post\n  operationId: x402Topup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video\n  method: get\n  operationId: getVideoMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/playlist\n  method: get\n  operationId: getPlaylistVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channel/videos\n  method: get\n  operationId: listChannelVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channel/resolve\n  method: get\n  operationId: resolveChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channel/latest\n  method: get\n  operationId: getChannelLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchYouTube\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transcript/batch\n  method: post\n  operationId: batchTranscripts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: getJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/transcripts\n  method: post\n  operationId: getSocialTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup\n  method: post\n  operationId: requestSignupCode\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signup/verify\n  method: post\n  operationId: claimApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/device/code\n  method: post\n  operationId: startDeviceAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/device/token\n  method: post\n  operationId: pollDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/subtextapi-com/agentic-access/subtextapi-com-agentic-access.yml
summary_line: 18 operations · 6 acting
tags:
- Transcripts
- YouTube
- API
- Social Media
- No‑code Automation
---
