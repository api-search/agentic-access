---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: taisly-com-api-key-management-api-openapi.yml
  format: yaml
  label: Taisly API Key Management API
  slug: taisly-com-api-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taisly-com/openapi/taisly-com-api-key-management-api-openapi.yml
- filename: taisly-com-platforms-api-openapi.yml
  format: yaml
  label: Taisly Platforms API
  slug: taisly-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taisly-com/openapi/taisly-com-platforms-api-openapi.yml
- filename: taisly-com-posts-api-openapi.yml
  format: yaml
  label: Taisly Posts API
  slug: taisly-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taisly-com/openapi/taisly-com-posts-api-openapi.yml
- filename: taisly-com-reposts-api-openapi.yml
  format: yaml
  label: Taisly Reposts API
  slug: taisly-com-reposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taisly-com/openapi/taisly-com-reposts-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Taisly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /user/api-key/revoke
operation_count: 11
overview: 'Taisly exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Taisly
provider_slug: taisly-com
slug: taisly-com-agentic-access
source_filename: taisly-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/taisly-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 5\n    acting: 6\n  by_consequence:\n    read: 5\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /user/api-key\n  method: get\n  operationId: getApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/api-key/generate\n  method: post\n  operationId: generateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/api-key/revoke\n  method: post\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /platform/platforms\n  method: get\n  operationId: getPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /post\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /post/history\n  method: get\n  operationId: getPostHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /post/cancelSchedule\n  method: get\n  operationId: cancelScheduledPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reposts\n  method: get\n  operationId: getReposts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repost/add\n  method: post\n  operationId: addRepost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /repost/delete\n  method: post\n  operationId: deleteRepost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repost/pause\n  method: post\n  operationId: pauseRepost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/taisly-com/agentic-access/taisly-com-agentic-access.yml
summary_line: 11 operations · 6 acting · 1 human-in-the-loop
tags:
- VideoPosting
- SocialMedia
- Automation
- API
- Scheduling
---
