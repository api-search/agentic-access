---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: nodehelix-io-chat-api-openapi.yml
  format: yaml
  label: NodeHelix Chat API
  slug: nodehelix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-chat-api-openapi.yml
- filename: nodehelix-io-images-api-openapi.yml
  format: yaml
  label: NodeHelix Images API
  slug: nodehelix-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-images-api-openapi.yml
- filename: nodehelix-io-models-api-openapi.yml
  format: yaml
  label: NodeHelix Models API
  slug: nodehelix-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-models-api-openapi.yml
- filename: nodehelix-io-videos-api-openapi.yml
  format: yaml
  label: NodeHelix Videos API
  slug: nodehelix-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-videos-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NodeHelix Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'NodeHelix exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NodeHelix
provider_slug: nodehelix-io
slug: nodehelix-io-agentic-access
source_filename: nodehelix-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nodehelix-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 5\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: post\n  operationId: createAnthropicMessage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /key\n  method: get\n  operationId: checkKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /images/edits\n  method: post\n  operationId: editImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/generations\n  method: post\n  operationId: createVideoJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/generations/{job_id}\n  method: get\n  operationId: getVideoJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nodehelix-io/agentic-access/nodehelix-io-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- OpenAI-Compatible
- Cloud
- VPS
- MCP
- Image Generation
- Video Generation
- Indonesia
---
