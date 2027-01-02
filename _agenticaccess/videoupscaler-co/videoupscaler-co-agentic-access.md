---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: videoupscaler-co-account-api-openapi.yml
  format: yaml
  label: VideoUpscaler Account API
  slug: videoupscaler-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-account-api-openapi.yml
- filename: videoupscaler-co-tasks-api-openapi.yml
  format: yaml
  label: VideoUpscaler Tasks API
  slug: videoupscaler-co-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-tasks-api-openapi.yml
- filename: videoupscaler-co-uploads-api-openapi.yml
  format: yaml
  label: VideoUpscaler Uploads API
  slug: videoupscaler-co-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-uploads-api-openapi.yml
- filename: videoupscaler-co-upscale-api-openapi.yml
  format: yaml
  label: VideoUpscaler Upscale API
  slug: videoupscaler-co-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videoupscaler-co/openapi/videoupscaler-co-upscale-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VideoUpscaler Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'VideoUpscaler exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VideoUpscaler
provider_slug: videoupscaler-co
slug: videoupscaler-co-agentic-access
source_filename: videoupscaler-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/videoupscaler-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /upscale\n  method: post\n  operationId: createUpscaleTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads\n  method: post\n  operationId: createUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{id}\n  method: get\n  operationId: getUpscaleTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: listUpscaleTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/videoupscaler-co/agentic-access/videoupscaler-co-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Artificial Intelligence
- Video
- Upscaling
- Online
- Media
---
