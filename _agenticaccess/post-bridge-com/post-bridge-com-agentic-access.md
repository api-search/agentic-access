---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: post-bridge-com-analytics-api-openapi.yml
  format: yaml
  label: Post Bridge Analytics API
  slug: post-bridge-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-analytics-api-openapi.yml
- filename: post-bridge-com-media-api-openapi.yml
  format: yaml
  label: Post Bridge Media API
  slug: post-bridge-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-media-api-openapi.yml
- filename: post-bridge-com-post-results-api-openapi.yml
  format: yaml
  label: Post Bridge Post Results API
  slug: post-bridge-com-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-post-results-api-openapi.yml
- filename: post-bridge-com-posts-api-openapi.yml
  format: yaml
  label: Post Bridge Posts API
  slug: post-bridge-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-posts-api-openapi.yml
- filename: post-bridge-com-social-accounts-api-openapi.yml
  format: yaml
  label: Post Bridge Social Accounts API
  slug: post-bridge-com-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-social-accounts-api-openapi.yml
consequence_counts:
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Post Bridge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Post Bridge exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Post Bridge
provider_slug: post-bridge-com
slug: post-bridge-com-agentic-access
source_filename: post-bridge-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/post-bridge-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 12\n    acting: 9\n  by_consequence:\n    read: 12\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/analytics\n  method: get\n  operationId: AnalyticsController_getAllAnalytics_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/sync\n  method: post\n  operationId: AnalyticsController_syncAnalytics_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/{id}\n  method: get\n  operationId: AnalyticsController_getAnalyticsById_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/{id}/daily\n  method: get\n  operationId: AnalyticsController_getAnalyticsDaily_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media\n  method: get\n  operationId: MediaController_getMedia_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}\n  method: get\n  operationId: MediaController_getMediaById_v1\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{id}\n  method: delete\n  operationId: MediaController_deleteMedia_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/upload-link\n  method: post\n  operationId: MediaController_createUploadLink_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/media/create-upload-url\n  method: post\n  operationId: MediaController_createUploadUrl_v1\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n  operationId: PostsController_getAllPosts_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts\n  method: post\n  operationId: PostsController_createPosts_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: get\n  operationId: PostsController_getPost_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/posts/{id}\n  method: patch\n  operationId: PostsController_updatePost_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{id}\n  method: delete\n  operationId: PostsController_deletePost_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/post-results\n  method: get\n  operationId: PostResultsController_getAllPostResults_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/post-results/{id}\n  method: get\n  operationId: PostResultsController_getPostResult_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts\n  method: get\n  operationId: SocialAccountsController_getAllSocialAccounts_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/connect-link\n  method: post\n  operationId: SocialAccountsController_createConnectLink_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}\n  method: get\n  operationId: SocialAccountsController_getSocialAccount_v1\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social-accounts/{id}\n  method: delete\n  operationId: SocialAccountsController_deleteSocialAccount_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social-accounts/{id}/instagram-audio\n  method: get\n  operationId: SocialAccountsController_searchInstagramAudio_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/post-bridge-com/agentic-access/post-bridge-com-agentic-access.yml
summary_line: 21 operations · 9 acting
tags:
- Social Media
- Scheduling
- Marketing
- Artificial Intelligence
- Automation
---
