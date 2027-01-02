---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 12
api_specs:
- filename: ravenpo-st-accounts-api-openapi.yml
  format: yaml
  label: Ravenpost Accounts API
  slug: ravenpo-st-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-accounts-api-openapi.yml
- filename: ravenpo-st-analytics-api-openapi.yml
  format: yaml
  label: Ravenpost Analytics API
  slug: ravenpo-st-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-analytics-api-openapi.yml
- filename: ravenpo-st-email-api-openapi.yml
  format: yaml
  label: Ravenpost Email API
  slug: ravenpo-st-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-email-api-openapi.yml
- filename: ravenpo-st-media-api-openapi.yml
  format: yaml
  label: Ravenpost Media API
  slug: ravenpo-st-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-media-api-openapi.yml
- filename: ravenpo-st-posts-api-openapi.yml
  format: yaml
  label: Ravenpost Posts API
  slug: ravenpo-st-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-posts-api-openapi.yml
- filename: ravenpo-st-reference-api-openapi.yml
  format: yaml
  label: Ravenpost Reference API
  slug: ravenpo-st-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-reference-api-openapi.yml
- filename: ravenpo-st-workspace-api-openapi.yml
  format: yaml
  label: Ravenpost Workspace API
  slug: ravenpo-st-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ravenpo-st/openapi/ravenpo-st-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ravenpost Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/emails
operation_count: 23
overview: 'Ravenpost exposes 23 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ravenpost
provider_slug: ravenpo-st
slug: ravenpo-st-agentic-access
source_filename: ravenpo-st-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/ravenpo-st-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 12\n    acting: 11\n  by_consequence:\n    read: 12\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: get\n  operationId:\
  \ getPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: post\n  operationId: postPosts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{id}/boards\n  method: get\n  operationId: getAccountsIdBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/bulk\n  method: post\n  operationId: postPostsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: get\n  operationId: getPostsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: patch\n  operationId: patchPostsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: delete\n  operationId: deletePostsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/schedule\n\
  \  method: post\n  operationId: postPostsIdSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/publish\n  method: post\n  operationId: postPostsIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}/retry\n  method: post\n  operationId: postPostsIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/media\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media\n  method: post\n  operationId: postMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/uploads\n  method: post\n  operationId: postMediaUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/{id}/variants\n  method: post\n  operationId:\
  \ postMediaIdVariants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/best-times\n  method: get\n  operationId: getBestTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/emails\n  method: post\n  operationId: postEmails\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/emails/{id}\n  method: get\n  operationId: getEmailsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email-templates\n  method: get\n  operationId: getEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queue-slots\n  method: get\n  operationId: getQueueSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/platforms\n  method: get\n  operationId: getPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ravenpo-st/agentic-access/ravenpo-st-agentic-access.yml
summary_line: 23 operations · 11 acting
tags:
- Social Media
- Scheduler
- Marketing Automation
- Influencer Tools
---
