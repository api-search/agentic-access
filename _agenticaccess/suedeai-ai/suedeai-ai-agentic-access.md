---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 22
api_specs:
- filename: suedeai-ai-a2a-api-openapi.yml
  format: yaml
  label: Suede A2a API
  slug: suedeai-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-a2a-api-openapi.yml
- filename: suedeai-ai-agents-api-openapi.yml
  format: yaml
  label: Suede Agents API
  slug: suedeai-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-agents-api-openapi.yml
- filename: suedeai-ai-ap2-api-openapi.yml
  format: yaml
  label: Suede Ap2 API
  slug: suedeai-ai-ap2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-ap2-api-openapi.yml
- filename: suedeai-ai-catalog-api-openapi.yml
  format: yaml
  label: Suede Catalog API
  slug: suedeai-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-catalog-api-openapi.yml
- filename: suedeai-ai-mcp-api-openapi.yml
  format: yaml
  label: Suede MCP API
  slug: suedeai-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-mcp-api-openapi.yml
- filename: suedeai-ai-services-api-openapi.yml
  format: yaml
  label: Suede Services API
  slug: suedeai-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-services-api-openapi.yml
- filename: suedeai-ai-suedelabs-api-openapi.yml
  format: yaml
  label: Suede Suede Labs API
  slug: suedeai-ai-suedelabs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-suedelabs-api-openapi.yml
- filename: suedeai-ai-well-known-api-openapi.yml
  format: yaml
  label: Suede .well Known API
  slug: suedeai-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suedeai-ai/openapi/suedeai-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 4
  read: 22
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Suede Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a/message:send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/{agent}/a2a/message:send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/{agent}/ap2/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/ap2/trusted-surface
operation_count: 38
overview: 'Suede exposes 38 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 12 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Suede
provider_slug: suedeai-ai
slug: suedeai-ai-agentic-access
source_filename: suedeai-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/agents-openapi.json, openapi/api-openapi.json, openapi/suedeai-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 16\n    connected: 22\n  by_consequence:\n    write: 12\n    read: 22\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: post\n  operationId: callMcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/catalog\n  method: get\n  operationId:\
  \ listPublishedAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/services\n  method: get\n  operationId: listCuratedBusinessServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: getX402Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getStudioAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a\n  method: get\n  operationId: getStudioA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a/message:send\n  method: post\n  operationId: sendStudioA2aMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/.well-known/agent-card.json\n  method: get\n  operationId: getPublishedAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/.well-known/x402\n  method: get\n  operationId: getPublishedAgentX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/a2a\n\
  \  method: get\n  operationId: getPublishedAgentA2a\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/a2a/message:send\n  method: post\n  operationId: sendPublishedAgentA2aMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/a2a/message:stream\n  method: post\n  operationId: streamPublishedAgentA2aMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/agents/{agent}/a2a/tasks\n  method: get\n  operationId: listPublishedAgentA2aTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/a2a/tasks/{taskId}\n  method: get\n  operationId: getPublishedAgentA2aTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/a2a/tasks/{taskId}:cancel\n  method: post\n  operationId: cancelPublishedAgentA2aTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/a2a/tasks/{taskId}/pushNotificationConfigs\n  method: post\n  operationId:\
  \ createPublishedAgentA2aPushNotificationConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/template\n  method: get\n  operationId: downloadPublishedAgentTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/run\n  method: post\n  operationId: runPublishedAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/po-match-gate-mkgu0/run\n  method: post\n  operationId:\
  \ runPublishedAgent_po_match_gate_mkgu0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/ap2.json\n  method: get\n  operationId: getAp2MerchantIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ap2-jwks.json\n  method: get\n  operationId: getAp2MerchantJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ap2-trusted-surface-jwks.json\n  method: get\n  operationId: getAp2TrustedSurfaceJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /ap2/authorize\n  method: get\n  operationId: openAp2TrustedSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ap2/trusted-surface\n  method: post\n  operationId: useAp2TrustedSurface\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/.well-known/ap2\n  method: get\n  operationId: getPublishedAgentAp2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/ap2/checkout\n  method: post\n  operationId: issuePublishedAgentAp2Checkout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /create-music\n  method: post\n  operationId: create_music\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/songs/{songId}\n  method: get\n  operationId: create_music_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/video\n  method: post\n  operationId: agent_video\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/video/{jobId}\n  method: get\n  operationId: agent_video_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/image\n  method: post\n  operationId: agent_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/image/{jobId}\n  method: get\n  operationId: agent_image_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /create-music\n  method: post\n  operationId: create_music\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/songs/{songId}\n  method: get\n  operationId: create_music_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/video\n  method: post\n  operationId: agent_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/video/{jobId}\n  method: get\n  operationId:\
  \ agent_video_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/image\n  method: post\n  operationId: agent_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/image/{jobId}\n  method: get\n  operationId: agent_image_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/suedeai-ai/agentic-access/suedeai-ai-agentic-access.yml
summary_line: 38 operations · 16 acting
tags:
- AI Engineering
- Digital Marketing
- White‑Label Platforms
- Search Optimization
- Business Automation
- Agency Services
---
