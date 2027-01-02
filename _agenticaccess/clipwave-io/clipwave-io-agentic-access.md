---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: clipwave-io-account-api-openapi.yml
  format: yaml
  label: ManyMotions Account API
  slug: clipwave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-account-api-openapi.yml
- filename: clipwave-io-gpt-api-openapi.yml
  format: yaml
  label: ManyMotions Gpt API
  slug: clipwave-io-gpt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-gpt-api-openapi.yml
- filename: clipwave-io-image-api-openapi.yml
  format: yaml
  label: ManyMotions Image API
  slug: clipwave-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-image-api-openapi.yml
- filename: clipwave-io-jobs-api-openapi.yml
  format: yaml
  label: ManyMotions Jobs API
  slug: clipwave-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-jobs-api-openapi.yml
- filename: clipwave-io-media-studio-api-openapi.yml
  format: yaml
  label: ManyMotions Media Studio API
  slug: clipwave-io-media-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-media-studio-api-openapi.yml
- filename: clipwave-io-models-api-openapi.yml
  format: yaml
  label: ManyMotions Models API
  slug: clipwave-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-models-api-openapi.yml
- filename: clipwave-io-video-api-openapi.yml
  format: yaml
  label: ManyMotions Video API
  slug: clipwave-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipwave-io/openapi/clipwave-io-video-api-openapi.yml
consequence_counts:
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ManyMotions Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'ManyMotions exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ManyMotions
provider_slug: clipwave-io
slug: clipwave-io-agentic-access
source_filename: clipwave-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/clipwave-io-video-creator-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/gpt/prefill\n  method: post\n  operationId: createPrefill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/media-forge-prefill\n  method: post\n  operationId: createMediaForgePrefill\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gpt/studio-prefill\n  method: post\n  operationId: createWorkflowStudioPrefill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/clipwave-io/agentic-access/clipwave-io-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Video Editing
- Generative Media
- MCP
- Marketing
---
