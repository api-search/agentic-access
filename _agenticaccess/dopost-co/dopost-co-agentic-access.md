---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: dopost-co-social-accounts-api-openapi.yml
  format: yaml
  label: dopost Social Accounts API
  slug: dopost-co-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-social-accounts-api-openapi.yml
- filename: dopost-co-analytics-api-openapi.yml
  format: yaml
  label: dopost Analytics API
  slug: dopost-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-analytics-api-openapi.yml
- filename: dopost-co-automations-api-openapi.yml
  format: yaml
  label: dopost Automations API
  slug: dopost-co-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-automations-api-openapi.yml
- filename: dopost-co-bio-page-api-openapi.yml
  format: yaml
  label: dopost Bio page API
  slug: dopost-co-bio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-bio-page-api-openapi.yml
- filename: dopost-co-media-api-openapi.yml
  format: yaml
  label: dopost Media API
  slug: dopost-co-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-media-api-openapi.yml
- filename: dopost-co-posts-api-openapi.yml
  format: yaml
  label: dopost Posts API
  slug: dopost-co-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-posts-api-openapi.yml
- filename: dopost-co-public-downloads-api-openapi.yml
  format: yaml
  label: dopost Public downloads API
  slug: dopost-co-public-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-public-downloads-api-openapi.yml
- filename: dopost-co-recurring-posts-api-openapi.yml
  format: yaml
  label: dopost Recurring posts API
  slug: dopost-co-recurring-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-recurring-posts-api-openapi.yml
- filename: dopost-co-workspaces-api-openapi.yml
  format: yaml
  label: dopost Workspaces API
  slug: dopost-co-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-workspaces-api-openapi.yml
consequence_counts:
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: dopost Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'dopost exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: dopost
provider_slug: dopost-co
slug: dopost-co-agentic-access
source_filename: dopost-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/dopost-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 5\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/post/publish\n  method: post\n  operationId: publishPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/post\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/post/{postId}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/post/{postId}\n  method: patch\n  operationId: reschedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/post/delete/{postId}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/social/accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/social/limits/{platform}\n  method: get\n  operationId: getPlatformLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/media\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/media\n  method: get\n  operationId: listMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/media/{mediaId}\n  method: delete\n  operationId: deleteMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dopost-co/agentic-access/dopost-co-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Social Media
- Scheduling
- Publishing
- Instagram
- Facebook
- TikTok
- Pinterest
- X / Twitter
- YouTube
- Content Management
- REST
---
