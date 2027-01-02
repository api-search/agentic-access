---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 29
api_specs:
- filename: blipbird-com-account-api-openapi.yml
  format: yaml
  label: Blipbird Account API
  slug: blipbird-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-account-api-openapi.yml
- filename: blipbird-com-agent-sign-up-api-openapi.yml
  format: yaml
  label: Blipbird Agent sign-up API
  slug: blipbird-com-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-agent-sign-up-api-openapi.yml
- filename: blipbird-com-x-api-openapi.yml
  format: yaml
  label: Blipbird X API
  slug: blipbird-com-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blipbird-com/openapi/blipbird-com-x-api-openapi.yml
consequence_counts:
  read: 29
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blipbird Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Blipbird exposes 30 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blipbird
provider_slug: blipbird-com
slug: blipbird-com-agentic-access
source_filename: blipbird-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/blipbird-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 29\n    acting: 1\n  by_consequence:\n    read: 29\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /x/search/posts\n  method: get\n  operationId: x_search_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/search/profiles\n  method: get\n  operationId: x_search_profiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}\n\
  \  method: get\n  operationId: x_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/status\n  method: get\n  operationId: x_profile_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/posts\n  method: get\n  operationId: x_profile_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/replies\n  method: get\n  operationId: x_profile_replies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/followers\n  method: get\n  operationId: x_followers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/following\n  method: get\n  operationId: x_following\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/follower-ids\n  method: get\n  operationId: x_follower_ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/subscriptions\n  method: get\n  operationId: x_profile_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/profiles/{handle}/articles\n  method: get\n  operationId: x_profile_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/relationship\n  method: get\n  operationId: x_relationship\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts/{id}\n  method: get\n  operationId: x_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts\n  method: get\n  operationId: x_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts/{id}/replies\n  method: get\n  operationId: x_post_replies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts/{id}/thread\n  method: get\n  operationId: x_post_thread\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts/{id}/reposters\n  method: get\n  operationId: x_post_reposters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/posts/{id}/article\n  method: get\n  operationId: x_post_article\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/trending\n  method: get\n  operationId: x_trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/communities/{id}\n  method: get\n  operationId: x_community\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /x/communities/{id}/posts\n  method: get\n  operationId: x_community_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/communities/{id}/members\n  method: get\n  operationId: x_community_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/communities/{id}/moderators\n  method: get\n  operationId: x_community_moderators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/lists/{id}/posts\n  method: get\n  operationId: x_list_posts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/lists/{id}/members\n  method: get\n  operationId: x_list_members\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/lists/{id}/followers\n  method: get\n  operationId: x_list_followers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/charges\n  method: get\n  operationId: account_charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/agent-sign-up\n  method: post\n  operationId: agent_sign_up_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/agent-sign-up/keys\n  method: post\n  operationId: agent_sign_up_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blipbird-com/agentic-access/blipbird-com-agentic-access.yml
summary_line: 30 operations · 1 acting
tags:
- Company
- Social Media
- X
- Search
- Free Tier
---
