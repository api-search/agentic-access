---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 15
api_specs:
- filename: freepost-io-accounts-api-openapi.yml
  format: yaml
  label: Freepost Accounts API
  slug: freepost-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-accounts-api-openapi.yml
- filename: freepost-io-analytics-api-openapi.yml
  format: yaml
  label: Freepost Analytics API
  slug: freepost-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-analytics-api-openapi.yml
- filename: freepost-io-comments-api-openapi.yml
  format: yaml
  label: Freepost Comments API
  slug: freepost-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-comments-api-openapi.yml
- filename: freepost-io-media-api-openapi.yml
  format: yaml
  label: Freepost Media API
  slug: freepost-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-media-api-openapi.yml
- filename: freepost-io-platforms-api-openapi.yml
  format: yaml
  label: Freepost Platforms API
  slug: freepost-io-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-platforms-api-openapi.yml
- filename: freepost-io-posts-api-openapi.yml
  format: yaml
  label: Freepost Posts API
  slug: freepost-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-posts-api-openapi.yml
- filename: freepost-io-profile-updates-api-openapi.yml
  format: yaml
  label: Freepost Profile Updates API
  slug: freepost-io-profile-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-profile-updates-api-openapi.yml
- filename: freepost-io-publications-api-openapi.yml
  format: yaml
  label: Freepost Publications API
  slug: freepost-io-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-publications-api-openapi.yml
- filename: freepost-io-schedules-api-openapi.yml
  format: yaml
  label: Freepost Schedules API
  slug: freepost-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-schedules-api-openapi.yml
- filename: freepost-io-usage-api-openapi.yml
  format: yaml
  label: Freepost Usage API
  slug: freepost-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-usage-api-openapi.yml
- filename: freepost-io-webhooks-api-openapi.yml
  format: yaml
  label: Freepost Webhooks API
  slug: freepost-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freepost-io/openapi/freepost-io-webhooks-api-openapi.yml
consequence_counts:
  read: 15
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Freepost Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Freepost exposes 37 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Freepost
provider_slug: freepost-io
slug: freepost-io-agentic-access
source_filename: freepost-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/freepost-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 15\n    acting: 22\n  by_consequence:\n    read: 15\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/accounts\n  method: get\n  operationId: accounts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: usage.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/platforms/rules\n  method:\
  \ get\n  operationId: platforms.rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts/{id}\n  method: get\n  operationId: posts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/posts/{id}\n  method: patch\n  operationId: posts.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}\n  method: delete\n  operationId: posts.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/publications/{id}\n  method: get\n  operationId: publications.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/media\n  method: post\n  operationId: media.upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/validate\n  method: post\n  operationId: posts.validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/posts\n  method: post\n  operationId: posts.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/publish\n  method: post\n  operationId: posts.publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/posts/{id}/schedule\n  method: post\n  operationId: posts.schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/{id}/cancel\n  method: post\n  operationId: schedules.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analytics/performance\n  method: get\n  operationId: analytics.performance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/performance/{targetId}\n  method: get\n  operationId: analytics.postPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/performance/refresh\n  method: post\n  operationId:\
  \ analytics.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analytics/reports\n  method: get\n  operationId: analytics.reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{id}/warmup\n  method: get\n  operationId: accounts.warmupGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{id}/warmup\n  method: put\n  operationId: accounts.warmupUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{id}/warmup/run-now\n  method: post\n  operationId: accounts.warmupRunNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/platforms/profile-rules\n  method: get\n  operationId: accounts.profileRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{id}/profile\n  method: get\n  operationId: accounts.profileGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{id}/profile/plan\n\
  \  method: post\n  operationId: accounts.profilePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{id}/profile/apply\n  method: post\n  operationId: accounts.profileApply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/profile-updates/{id}\n  method: get\n  operationId: accounts.profileStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comments\n  method: get\n  operationId:\
  \ comments.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comments/refresh\n  method: post\n  operationId: comments.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comments/{id}/triage\n  method: patch\n  operationId: comments.triage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comments/{id}/draft-reply\n  method: post\n  operationId: comments.draftReply\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: webhooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: webhooks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: patch\n  operationId: webhooks.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: webhooks.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/rotate-secret\n  method: post\n  operationId: webhooks.rotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/test\n  method: post\n  operationId: webhooks.test\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}/deliveries\n  method: get\n  operationId: webhooks.listDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}/deliveries/{deliveryId}/redeliver\n  method: post\n  operationId: webhooks.redeliver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/freepost-io/agentic-access/freepost-io-agentic-access.yml
summary_line: 37 operations · 22 acting
tags:
- Company
- Social Media
- Social Media Management
- Publishing
- Scheduling
- MCP
- AI Agents
- Webhook
- Analytics
- China
---
