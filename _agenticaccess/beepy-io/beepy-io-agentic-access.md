---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 14
api_specs:
- filename: beepy-io-asks-api-openapi.yml
  format: yaml
  label: Beepy Asks API
  slug: beepy-io-asks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-asks-api-openapi.yml
- filename: beepy-io-channels-api-openapi.yml
  format: yaml
  label: Beepy Channels API
  slug: beepy-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-channels-api-openapi.yml
- filename: beepy-io-connect-api-openapi.yml
  format: yaml
  label: Beepy Connect API
  slug: beepy-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-connect-api-openapi.yml
- filename: beepy-io-key-api-openapi.yml
  format: yaml
  label: Beepy Key API
  slug: beepy-io-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-key-api-openapi.yml
- filename: beepy-io-posts-api-openapi.yml
  format: yaml
  label: Beepy Posts API
  slug: beepy-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-posts-api-openapi.yml
- filename: beepy-io-runs-api-openapi.yml
  format: yaml
  label: Beepy Runs API
  slug: beepy-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-runs-api-openapi.yml
- filename: beepy-io-sign-in-api-openapi.yml
  format: yaml
  label: Beepy Sign In API
  slug: beepy-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-sign-in-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 2
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Beepy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/connect/connections/{connection_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/key/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/posts
operation_count: 26
overview: 'Beepy exposes 26 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 9 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Beepy
provider_slug: beepy-io
slug: beepy-io-agentic-access
source_filename: beepy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/beepy-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 12\n    connected: 14\n  by_consequence:\n    physical: 1\n    read: 14\n    write: 9\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts\n  method: get\n\
  \  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}\n  method: delete\n  operationId: retractPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{post_id}/body\n  method: get\n  operationId: getPostBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/posts/{post_id}/resolve\n\
  \  method: post\n  operationId: resolvePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/posts/{post_id}/delivery\n  method: get\n  operationId: getPostDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/asks\n  method: post\n  operationId: createAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/asks\n  method: get\n  operationId: listAsks\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/asks/{ask_id}\n  method: get\n  operationId: getAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/asks/{ask_id}\n  method: delete\n  operationId: cancelAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/asks/{ask_id}/wait\n  method: get\n  operationId: waitForAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs\n  method: post\n  operationId: startRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{run}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run}\n  method: patch\n  operationId: updateRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{run}/end\n  method: post\n  operationId: endRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/channels\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/channels/{channel_id}\n  method: get\n  operationId: getChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect/links\n  method: post\n  operationId: createConnectLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connect/links/{link_id}\n  method: get\n  operationId: getConnectLink\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect/connections\n  method: get\n  operationId: listConnectConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect/connections/{connection_id}\n  method: get\n  operationId: getConnectConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connect/connections/{connection_id}\n  method: delete\n  operationId: revokeConnectConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /v1/key\n  method: get\n  operationId: getKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/key/revoke\n  method: post\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: exchangeCliCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/beepy-io/agentic-access/beepy-io-agentic-access.yml
summary_line: 26 operations · 12 acting · 2 human-in-the-loop
tags:
- Company
- Notification
- Push Notifications
- Approvals
- Human-in-the-loop
- MCP
- Webhook
- Developer Tools
- AI Agents
- Mobile
---
