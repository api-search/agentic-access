---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 8
api_specs:
- filename: photoaistudio-com-account-api-openapi.yml
  format: yaml
  label: AI Photo Studio Account API
  slug: photoaistudio-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-account-api-openapi.yml
- filename: photoaistudio-com-commerce-api-openapi.yml
  format: yaml
  label: AI Photo Studio Commerce API
  slug: photoaistudio-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-commerce-api-openapi.yml
- filename: photoaistudio-com-discovery-api-openapi.yml
  format: yaml
  label: AI Photo Studio Discovery API
  slug: photoaistudio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-discovery-api-openapi.yml
- filename: photoaistudio-com-generation-api-openapi.yml
  format: yaml
  label: AI Photo Studio Generation API
  slug: photoaistudio-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-generation-api-openapi.yml
- filename: photoaistudio-com-mcp-api-openapi.yml
  format: yaml
  label: AI Photo Studio MCP API
  slug: photoaistudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoaistudio-com/openapi/photoaistudio-com-mcp-api-openapi.yml
consequence_counts:
  read: 8
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AI Photo Studio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'AI Photo Studio exposes 15 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AI Photo Studio
provider_slug: photoaistudio-com
slug: photoaistudio-com-agentic-access
source_filename: photoaistudio-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/photoaistudio-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 8\n    acting: 7\n  by_consequence:\n    read: 8\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent/capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/commerce/products\n\
  \  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos:read\n    - photos:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/upload\n  method: post\n  operationId: uploadImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos:read\n    - photos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/generate\n  method: post\n  operationId: generatePhotos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - photos:read\n    - photos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/edit\n  method: post\n  operationId: editImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos:read\n    - photos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/video\n  method: post\n  operationId: generateVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos:read\n    - photos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/predictions\n  method: get\n  operationId: listPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos:read\n    - photos:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/predictions/{id}\n  method: get\n  operationId: getPrediction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - photos:read\n    - photos:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - photos:read\n    - photos:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/register\n  method: post\n  operationId: oauthRegisterClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/photoaistudio-com/agentic-access/photoaistudio-com-agentic-access.yml
summary_line: 15 operations · 7 acting
tags:
- Artificial Intelligence
- Photos
- Image Generation
- Video
- Marketing
---
