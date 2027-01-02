---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 7
api_specs:
- filename: socialrobot-io-accounts-api-openapi.yml
  format: yaml
  label: SocialRobot Accounts API
  slug: socialrobot-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-accounts-api-openapi.yml
- filename: socialrobot-io-analytics-api-openapi.yml
  format: yaml
  label: SocialRobot Analytics API
  slug: socialrobot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-analytics-api-openapi.yml
- filename: socialrobot-io-media-api-openapi.yml
  format: yaml
  label: SocialRobot Media API
  slug: socialrobot-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-media-api-openapi.yml
- filename: socialrobot-io-pinterest-api-openapi.yml
  format: yaml
  label: SocialRobot Pinterest API
  slug: socialrobot-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-pinterest-api-openapi.yml
- filename: socialrobot-io-posts-api-openapi.yml
  format: yaml
  label: SocialRobot Posts API
  slug: socialrobot-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-posts-api-openapi.yml
- filename: socialrobot-io-schedulers-api-openapi.yml
  format: yaml
  label: SocialRobot Schedulers API
  slug: socialrobot-io-schedulers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-schedulers-api-openapi.yml
- filename: socialrobot-io-tiktok-api-openapi.yml
  format: yaml
  label: SocialRobot Tik Tok API
  slug: socialrobot-io-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialrobot-io/openapi/socialrobot-io-tiktok-api-openapi.yml
consequence_counts:
  read: 7
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SocialRobot Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'SocialRobot exposes 24 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SocialRobot
provider_slug: socialrobot-io
slug: socialrobot-io-agentic-access
source_filename: socialrobot-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/socialrobot-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 17\n    connected: 7\n  by_consequence:\n    write: 17\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /posts\n  method: post\n  operationId: socialPost-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: get\n  operationId: socialPost.getAll\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: delete\n  operationId: socialPost-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: patch\n  operationId: socialPost-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: socialPost.getById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /posts/{id}/schedule\n  method: patch\n  operationId: socialPost-updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instagram/create\n  method: post\n  operationId: instagram-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bluesky/create\n  method: post\n  operationId: bluesky-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /x/create\n  method: post\n  operationId: twitter-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /linkedin/create\n  method: post\n  operationId: linkedin-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pinterest/boards/{accountId}\n  method: get\n  operationId: pinterest-getBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pinterest/boards/{accountId}\n\
  \  method: post\n  operationId: pinterest-createBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pinterest/boards/{accountId}/{boardId}\n  method: get\n  operationId: pinterest-getBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pinterest/create\n  method: post\n  operationId: pinterest-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/create\n  method: post\n  operationId: tiktok-create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tiktok/creator-info/{accountId}\n  method: get\n  operationId: tiktok-getCreatorInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tiktok/posts-with-analytics/{accountId}\n  method: get\n  operationId: tiktok-getPostsWithAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mastodon/create\n  method: post\n  operationId: mastodon-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/create\n  method: post\n  operationId: threads-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facebook/create\n  method: post\n  operationId: facebook-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /googlebusiness/create\n  method: post\n  operationId: googleBusiness-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/upload-url\n  method: post\n  operationId: media-getUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/from-url\n  method: post\n  operationId: media-uploadFromUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: accounts-listConnected\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/socialrobot-io/agentic-access/socialrobot-io-agentic-access.yml
summary_line: 24 operations · 17 acting
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Small Business
- Automation
---
