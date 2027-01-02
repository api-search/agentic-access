---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: dawnwood-ai-contents-api-openapi.yml
  format: yaml
  label: Dawnwood Contents API
  slug: dawnwood-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-contents-api-openapi.yml
- filename: dawnwood-ai-models-api-openapi.yml
  format: yaml
  label: Dawnwood Models API
  slug: dawnwood-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-models-api-openapi.yml
- filename: dawnwood-ai-video-api-openapi.yml
  format: yaml
  label: Dawnwood Video API
  slug: dawnwood-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-video-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dawnwood Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Dawnwood exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dawnwood
provider_slug: dawnwood-ai
slug: dawnwood-ai-agentic-access
source_filename: dawnwood-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dawnwood-ai-models-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 2\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/video/generations\n  method: post\n  operationId: createVideoGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video/generations/{id}\n  method: get\n  operationId: getVideoGeneration\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contents/generations/tasks\n  method: post\n  operationId: createContentsGenerationTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contents/generations/tasks/{id}\n  method: get\n  operationId: getContentsGenerationTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/usage\n  method: get\n\
  \  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dawnwood-ai/agentic-access/dawnwood-ai-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- AI Video
- Video Generation
- Generative AI
- Short Drama
- MCP
- Media Production
- Social publishing
---
