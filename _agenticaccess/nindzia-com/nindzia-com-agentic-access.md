---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: nindzia-com-account-api-openapi.yml
  format: yaml
  label: PulsePost Account API
  slug: nindzia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-account-api-openapi.yml
- filename: nindzia-com-channels-api-openapi.yml
  format: yaml
  label: PulsePost Channels API
  slug: nindzia-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-channels-api-openapi.yml
- filename: nindzia-com-posts-api-openapi.yml
  format: yaml
  label: PulsePost Posts API
  slug: nindzia-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-posts-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PulsePost Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'PulsePost exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PulsePost
provider_slug: nindzia-com
slug: nindzia-com-agentic-access
source_filename: nindzia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/nindzia-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /integrations\n  method: get\n  operationId: listChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /is-connected\n  method: get\n  operationId: isConnected\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId:\
  \ listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upload-from-url\n  method: post\n  operationId: uploadFromUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nindzia-com/agentic-access/nindzia-com-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Social Media
- Scheduling
- Publishing
- Content Management
- Marketing
- MCP
- Webhook
---
