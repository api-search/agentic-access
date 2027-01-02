---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 16
api_specs:
- filename: bulkit-io-channels-api-openapi.yml
  format: yaml
  label: Bulkit Channels API
  slug: bulkit-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-channels-api-openapi.yml
- filename: bulkit-io-media-api-openapi.yml
  format: yaml
  label: Bulkit Media API
  slug: bulkit-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-media-api-openapi.yml
- filename: bulkit-io-platforms-api-openapi.yml
  format: yaml
  label: Bulkit Platforms API
  slug: bulkit-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-platforms-api-openapi.yml
- filename: bulkit-io-posts-api-openapi.yml
  format: yaml
  label: Bulkit Posts API
  slug: bulkit-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-posts-api-openapi.yml
- filename: bulkit-io-stats-api-openapi.yml
  format: yaml
  label: Bulkit Stats API
  slug: bulkit-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-stats-api-openapi.yml
- filename: bulkit-io-tags-api-openapi.yml
  format: yaml
  label: Bulkit Tags API
  slug: bulkit-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-tags-api-openapi.yml
- filename: bulkit-io-usage-api-openapi.yml
  format: yaml
  label: Bulkit Usage API
  slug: bulkit-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-usage-api-openapi.yml
- filename: bulkit-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulkit Webhooks API
  slug: bulkit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulkit-io/openapi/bulkit-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 16
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bulkit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /public/v1/webhooks/{id}/test
operation_count: 34
overview: 'Bulkit exposes 34 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 17 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bulkit
provider_slug: bulkit-io
slug: bulkit-io-agentic-access
source_filename: bulkit-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/bulkit-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 16\n    acting: 18\n  by_consequence:\n    read: 16\n    write: 17\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /public/v1/channels\n  method: get\n  operationId: PublicChannelsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/channels/{id}/capabilities\n  method: get\n  operationId: PublicChannelsController_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/channels/{id}/options/{key}/choices\n  method: get\n  operationId: PublicChannelsController_searchOptionChoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/media\n  method: get\n  operationId: PublicMediaController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/media\n  method: post\n  operationId: PublicMediaController_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/media/uploads\n  method: post\n  operationId: PublicMediaController_startUpload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/media/uploads/{id}\n  method: delete\n  operationId: PublicMediaController_abortUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/media/uploads/{id}/complete\n  method: post\n  operationId: PublicMediaController_completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/media/uploads/{id}/parts\n  method: post\n  operationId: PublicMediaController_signUploadParts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/media/{id}\n  method: delete\n  operationId: PublicMediaController_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/platforms\n  method: get\n  operationId: PublicPlatformsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/posts\n  method: get\n  operationId: PublicPostsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/posts\n  method: post\n  operationId: PublicPostsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}\n  method: get\n  operationId: PublicPostsController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/posts/{id}\n  method: put\n  operationId: PublicPostsController_replace\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}\n  method: delete\n  operationId: PublicPostsController_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}/comments\n  method: get\n  operationId: PublicPostsController_listComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/posts/{id}/comments/{commentId}/replies\n  method: post\n  operationId: PublicPostsController_replyToComment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}/metrics\n  method: get\n  operationId: PublicPostsController_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/posts/{id}/publish\n  method: post\n  operationId: PublicPostsController_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}/retract\n  method: post\n  operationId: PublicPostsController_retract\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/posts/{id}/revise\n  method: post\n  operationId: PublicPostsController_revise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/stats\n  method: get\n  operationId: PublicStatsController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/stats/insights\n  method: get\n  operationId: PublicStatsController_insights\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/tags\n  method: get\n  operationId: PublicTagsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/usage\n  method: get\n  operationId: PublicUsageController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/webhooks\n  method: get\n  operationId: PublicWebhooksController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/webhooks\n  method: post\n  operationId: PublicWebhooksController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/webhooks/{id}\n  method: get\n  operationId: PublicWebhooksController_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/webhooks/{id}\n  method: put\n  operationId: PublicWebhooksController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/webhooks/{id}\n  method: delete\n  operationId: PublicWebhooksController_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/webhooks/{id}/deliveries\n  method: get\n  operationId: PublicWebhooksController_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/webhooks/{id}/roll-secret\n  method: post\n  operationId: PublicWebhooksController_rollSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/webhooks/{id}/test\n  method: post\n  operationId: PublicWebhooksController_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bulkit-io/agentic-access/bulkit-io-agentic-access.yml
summary_line: 34 operations · 18 acting
tags:
- Company
- Social Media
- Marketing
- Automation
---
