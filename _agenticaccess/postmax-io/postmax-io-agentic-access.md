---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 11
api_specs:
- filename: postmax-io-automations-api-openapi.yml
  format: yaml
  label: PostMax Automations API
  slug: postmax-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-automations-api-openapi.yml
- filename: postmax-io-clipping-jobs-api-openapi.yml
  format: yaml
  label: PostMax Clipping jobs API
  slug: postmax-io-clipping-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clipping-jobs-api-openapi.yml
- filename: postmax-io-clips-and-media-api-openapi.yml
  format: yaml
  label: PostMax Clips and media API
  slug: postmax-io-clips-and-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clips-and-media-api-openapi.yml
- filename: postmax-io-posts-api-openapi.yml
  format: yaml
  label: PostMax Posts API
  slug: postmax-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-posts-api-openapi.yml
- filename: postmax-io-webhooks-api-openapi.yml
  format: yaml
  label: PostMax Webhooks API
  slug: postmax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-webhooks-api-openapi.yml
- filename: postmax-io-workspace-api-openapi.yml
  format: yaml
  label: PostMax Workspace API
  slug: postmax-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-workspace-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PostMax Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhooks/{id}
operation_count: 22
overview: 'PostMax exposes 22 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 10 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PostMax
provider_slug: postmax-io
slug: postmax-io-agentic-access
source_filename: postmax-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/postmax-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 11\n    acting: 11\n  by_consequence:\n    read: 11\n    write: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /context\n  method: get\n  operationId: getContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources\n  method: get\n  operationId: listResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clip-operations\n\
  \  method: post\n  operationId: createClipOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /operations/{id}\n  method: get\n  operationId: getOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /operations/{id}/results\n  method: get\n  operationId: getOperationResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /projects/{id}/clips/{clipId}\n  method: get\n  operationId: getClip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{id}/clips/{clipId}\n  method: patch\n  operationId: editClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}/clips/{clipId}/renders\n  method: post\n  operationId: renderClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media-links\n  method: post\n  operationId:\
  \ createMediaLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /post-operations\n  method: post\n  operationId: createPostOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}/cancel\n  method: post\n  operationId: cancelPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/schedule\n  method: patch\n  operationId: reschedulePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /automations/{id}\n  method: get\n  operationId: getAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /automation-operations\n  method: post\n  operationId: createAutomationOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automations/{id}/pause\n  method: post\n  operationId: pauseAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/rotate\n  method: post\n  operationId: rotateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/postmax-io/agentic-access/postmax-io-agentic-access.yml
summary_line: 22 operations · 11 acting · 1 human-in-the-loop
tags:
- Company
- Video
- Clipping
- Social Media
- Scheduling
- Content Repurposing
- Artificial Intelligence
- MCP
---
