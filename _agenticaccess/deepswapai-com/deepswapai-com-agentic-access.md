---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: deepswapai-com-batch-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Batch photo API
  slug: deepswapai-com-batch-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-batch-photo-api-openapi.yml
- filename: deepswapai-com-gif-api-openapi.yml
  format: yaml
  label: DeepSwapAI GIF API
  slug: deepswapai-com-gif-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-gif-api-openapi.yml
- filename: deepswapai-com-group-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Group photo API
  slug: deepswapai-com-group-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-group-photo-api-openapi.yml
- filename: deepswapai-com-photo-api-openapi.yml
  format: yaml
  label: DeepSwapAI Photo API
  slug: deepswapai-com-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-photo-api-openapi.yml
- filename: deepswapai-com-video-api-openapi.yml
  format: yaml
  label: DeepSwapAI Video API
  slug: deepswapai-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepswapai-com/openapi/deepswapai-com-video-api-openapi.yml
consequence_counts:
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DeepSwapAI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'DeepSwapAI exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DeepSwapAI
provider_slug: deepswapai-com
slug: deepswapai-com-agentic-access
source_filename: deepswapai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/deepswapai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 5\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ai-tasks\n  method: post\n  operationId: createPhotoFaceSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-tasks\n  method: get\n  operationId: getPhotoFaceSwap\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-tasks/batch-face-swap\n  method: post\n  operationId: createBatchPhotoFaceSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-tasks/batch-face-swap\n  method: get\n  operationId: getBatchPhotoFaceSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-tasks/multi-face-swap\n  method: post\n  operationId: createGroupPhotoFaceSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-tasks/multi-face-swap\n  method: get\n  operationId: getGroupPhotoFaceSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-tasks/video\n  method: post\n  operationId: createVideoFaceSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-tasks/video\n  method: get\n  operationId: getVideoFaceSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-tasks/gif\n  method: post\n  operationId: createGifFaceSwap\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-tasks/gif\n  method: get\n  operationId: getGifFaceSwap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/deepswapai-com/agentic-access/deepswapai-com-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Artificial Intelligence
- Face Swap
- Image Processing
- Synthetic Media
- Deep Learning
---
