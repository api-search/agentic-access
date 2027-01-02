---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: genmagic-agent-api-openapi.yml
  format: yaml
  label: GenMagic Agent API
  slug: genmagic-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-agent-api-openapi.yml
- filename: genmagic-audio-api-openapi.yml
  format: yaml
  label: GenMagic Audio API
  slug: genmagic-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-audio-api-openapi.yml
- filename: genmagic-benchmarks-api-openapi.yml
  format: yaml
  label: GenMagic Benchmarks API
  slug: genmagic-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-benchmarks-api-openapi.yml
- filename: genmagic-images-api-openapi.yml
  format: yaml
  label: GenMagic Images API
  slug: genmagic-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-images-api-openapi.yml
- filename: genmagic-models-api-openapi.yml
  format: yaml
  label: GenMagic Models API
  slug: genmagic-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-models-api-openapi.yml
- filename: genmagic-text-api-openapi.yml
  format: yaml
  label: GenMagic Text API
  slug: genmagic-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-text-api-openapi.yml
- filename: genmagic-usage-api-openapi.yml
  format: yaml
  label: GenMagic Usage API
  slug: genmagic-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-usage-api-openapi.yml
- filename: genmagic-videos-api-openapi.yml
  format: yaml
  label: GenMagic Videos API
  slug: genmagic-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-videos-api-openapi.yml
- filename: genmagic-billing-api-openapi.yml
  format: yaml
  label: GenMagic Billing API
  slug: genmagic-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-billing-api-openapi.yml
- filename: genmagic-chat-completions-api-openapi.yml
  format: yaml
  label: GenMagic Chat Completions API
  slug: genmagic-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genmagic/openapi/genmagic-chat-completions-api-openapi.yml
consequence_counts:
  read: 8
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GenMagic Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'GenMagic exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GenMagic
provider_slug: genmagic
slug: genmagic-agentic-access
source_filename: genmagic-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/genmagic-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 8\n    connected: 8\n  by_consequence:\n    write: 8\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/text\n  method: post\n  operationId: createText\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/generations\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/images/edits\n  method: post\n  operationId: editImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audio/speech\n  method: post\n  operationId: createSpeech\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audio/music\n  method: post\n  operationId: createMusic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/{id}\n\
  \  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos/{id}/content\n  method: get\n  operationId: downloadVideoContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models/{id}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/models/changes\n  method: get\n  operationId: listModelChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/benchmarks\n  method: get\n  operationId: listBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/benchmarks/{id}\n  method: get\n  operationId: getBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/turn\n  method: post\n  operationId: agentTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/genmagic/agentic-access/genmagic-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Company
- Artificial Intelligence
- Generative AI
- Media
- Subscription
- Pay-as-you-go
- OpenAI-Compatible
- MCP
---
