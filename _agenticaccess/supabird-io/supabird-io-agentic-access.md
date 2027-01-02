---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 13
api_specs:
- filename: supabird-io-account-api-openapi.yml
  format: yaml
  label: SupaBird Account API
  slug: supabird-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-account-api-openapi.yml
- filename: supabird-io-analytics-api-openapi.yml
  format: yaml
  label: SupaBird Analytics API
  slug: supabird-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-analytics-api-openapi.yml
- filename: supabird-io-ideas-api-openapi.yml
  format: yaml
  label: SupaBird Ideas API
  slug: supabird-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-ideas-api-openapi.yml
- filename: supabird-io-library-api-openapi.yml
  format: yaml
  label: SupaBird Library API
  slug: supabird-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-library-api-openapi.yml
- filename: supabird-io-media-api-openapi.yml
  format: yaml
  label: SupaBird Media API
  slug: supabird-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-media-api-openapi.yml
- filename: supabird-io-posting-slots-api-openapi.yml
  format: yaml
  label: SupaBird Posting slots API
  slug: supabird-io-posting-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posting-slots-api-openapi.yml
- filename: supabird-io-posts-api-openapi.yml
  format: yaml
  label: SupaBird Posts API
  slug: supabird-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supabird-io/openapi/supabird-io-posts-api-openapi.yml
consequence_counts:
  read: 13
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SupaBird Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'SupaBird exposes 22 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SupaBird
provider_slug: supabird-io
slug: supabird-io-agentic-access
source_filename: supabird-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/supabird-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 13\n    acting: 9\n  by_consequence:\n    read: 13\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/social-sets\n  method: get\n  operationId: listSocialSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n\
  - path: /v1/socials\n  method: get\n  operationId: listSocials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/posts/scheduled\n  method: get\n  operationId: listScheduledPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posts/published\n  method: get\n  operationId: listPublishedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posts/{id}\n  method: delete\n  operationId: unschedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/drafts\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/drafts\n  method: get\n  operationId: listDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posts/{id}/schedule\n  method: post\n  operationId: scheduleDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/saved-posts\n  method: get\n  operationId: listSavedPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/ideas\n  method: post\n  operationId:\
  \ generateIdeas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/media\n  method: post\n  operationId: createMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/media/{id}\n  method: get\n  operationId: getMedia\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/reports/daily\n  method: get\n  operationId: getDailyReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/analytics/overview\n  method: get\n  operationId: getOverviewAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posting-slots\n  method: get\n  operationId: listPostingSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - supabird\n- path: /v1/posting-slots\n  method: post\n  operationId: createPostingSlot\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/posting-slots/{id}\n  method: patch\n  operationId: updatePostingSlot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - supabird\n- path: /v1/posting-slots/{id}\n  method: delete\n  operationId: deletePostingSlot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n    scope:\n    - supabird\n"
source_yaml_url: https://artifacts.apis.io/supabird-io/agentic-access/supabird-io-agentic-access.yml
summary_line: 22 operations · 9 acting
tags:
- Company
- Social Media
- Artificial Intelligence
- Marketing
- Content Generation
---
