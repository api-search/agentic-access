---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: post-mesh-com-analytics-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Analytics API
  slug: post-mesh-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-analytics-api-openapi.yml
- filename: post-mesh-com-connections-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Connections API
  slug: post-mesh-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-connections-api-openapi.yml
- filename: post-mesh-com-media-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Media API
  slug: post-mesh-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-media-api-openapi.yml
- filename: post-mesh-com-posts-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Posts API
  slug: post-mesh-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-posts-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 株式会社キャリースルー Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: '株式会社キャリースルー exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 株式会社キャリースルー
provider_slug: post-mesh-com
slug: post-mesh-com-agentic-access
source_filename: post-mesh-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/post-mesh-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/upload-url\n  method: post\n  operationId: createMediaUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/posts\n  method: get\n  operationId: listAnalyticsPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: delete\n  operationId: cancelPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/post-mesh-com/agentic-access/post-mesh-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- SNS
- Artificial Intelligence
---
