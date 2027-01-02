---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 8
api_specs:
- filename: opentweet-io-accounts-api-openapi.yml
  format: yaml
  label: OpenTweet Accounts API
  slug: opentweet-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-accounts-api-openapi.yml
- filename: opentweet-io-analytics-api-openapi.yml
  format: yaml
  label: OpenTweet Analytics API
  slug: opentweet-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-analytics-api-openapi.yml
- filename: opentweet-io-articles-api-openapi.yml
  format: yaml
  label: OpenTweet Articles API
  slug: opentweet-io-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-articles-api-openapi.yml
- filename: opentweet-io-cross-posting-api-openapi.yml
  format: yaml
  label: OpenTweet Cross Posting API
  slug: opentweet-io-cross-posting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-cross-posting-api-openapi.yml
- filename: opentweet-io-media-api-openapi.yml
  format: yaml
  label: OpenTweet Media API
  slug: opentweet-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-media-api-openapi.yml
- filename: opentweet-io-posts-api-openapi.yml
  format: yaml
  label: OpenTweet Posts API
  slug: opentweet-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentweet-io/openapi/opentweet-io-posts-api-openapi.yml
consequence_counts:
  read: 8
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenTweet Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'OpenTweet exposes 18 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenTweet
provider_slug: opentweet-io
slug: opentweet-io-agentic-access
source_filename: opentweet-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/opentweet-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 8\n    acting: 10\n  by_consequence:\n    read: 8\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/publish\n  method: post\n  operationId: publishPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/batch-schedule\n\
  \  method: post\n  operationId: batchSchedulePosts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/import-csv\n  method: post\n  operationId: importPostsFromCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: post\n  operationId: createArticle\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{id}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{id}\n  method: put\n  operationId: updateArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{id}\n  method: delete\n  operationId: deleteArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/{id}/publish\n  method: post\n  operationId: publishArticle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cross-posting\n  method: get\n  operationId: getCrossPostingSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/overview\n  method: get\n  operationId: getAnalyticsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/opentweet-io/agentic-access/opentweet-io-agentic-access.yml
summary_line: 18 operations · 10 acting
tags:
- Social Media
- Twitter
- X
- Scheduling
- Bluesky
- LinkedIn
- MCP
- AI Agents
- Content Automation
- Analytics
---
