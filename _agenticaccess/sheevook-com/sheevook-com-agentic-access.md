---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: sheevook-com-account-api-openapi.yml
  format: yaml
  label: Sheevook Account API
  slug: sheevook-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-account-api-openapi.yml
- filename: sheevook-com-analytics-api-openapi.yml
  format: yaml
  label: Sheevook Analytics API
  slug: sheevook-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-analytics-api-openapi.yml
- filename: sheevook-com-content-api-openapi.yml
  format: yaml
  label: Sheevook Content API
  slug: sheevook-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-content-api-openapi.yml
- filename: sheevook-com-inbox-api-openapi.yml
  format: yaml
  label: Sheevook Inbox API
  slug: sheevook-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-inbox-api-openapi.yml
- filename: sheevook-com-media-api-openapi.yml
  format: yaml
  label: Sheevook Media API
  slug: sheevook-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-media-api-openapi.yml
- filename: sheevook-com-posts-api-openapi.yml
  format: yaml
  label: Sheevook Posts API
  slug: sheevook-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-posts-api-openapi.yml
- filename: sheevook-com-webhooks-api-openapi.yml
  format: yaml
  label: Sheevook Webhooks API
  slug: sheevook-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheevook-com/openapi/sheevook-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sheevook Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /media/uploads/{id}/parts/{n}
operation_count: 14
overview: 'Sheevook exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sheevook
provider_slug: sheevook-com
slug: sheevook-com-agentic-access
source_filename: sheevook-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/sheevook-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - analytics:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content\n\
  \  method: get\n  operationId: listContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/{id}\n  method: get\n  operationId: getContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/{id}/schedule-request\n  method: post\n  operationId: requestSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    scope:\n    - content:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbox\n  method: get\n  operationId: listInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inbox:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media\n  method: post\n  operationId: importMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/uploads\n  method: post\n  operationId: openUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - media:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/uploads/{id}/parts/{n}\n  method: put\n  operationId: sendUploadPart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - media:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sheevook-com/agentic-access/sheevook-com-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Social Media
- Marketing
- Software-as-a-Service
- Publishing
- Automation
---
