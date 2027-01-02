---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: trendswap-app-account-credits-api-openapi.yml
  format: yaml
  label: TrendSwap Account & Credits API
  slug: trendswap-app-account-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-account-credits-api-openapi.yml
- filename: trendswap-app-media-portraits-api-openapi.yml
  format: yaml
  label: TrendSwap Media & Portraits API
  slug: trendswap-app-media-portraits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-media-portraits-api-openapi.yml
- filename: trendswap-app-model-context-protocol-mcp-api-openapi.yml
  format: yaml
  label: TrendSwap Model Context Protocol (MCP) API
  slug: trendswap-app-model-context-protocol-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-model-context-protocol-mcp-api-openapi.yml
- filename: trendswap-app-system-api-openapi.yml
  format: yaml
  label: TrendSwap System API
  slug: trendswap-app-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-system-api-openapi.yml
- filename: trendswap-app-templates-api-openapi.yml
  format: yaml
  label: TrendSwap Templates API
  slug: trendswap-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-templates-api-openapi.yml
- filename: trendswap-app-video-generation-api-openapi.yml
  format: yaml
  label: TrendSwap Video Generation API
  slug: trendswap-app-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendswap-app/openapi/trendswap-app-video-generation-api-openapi.yml
consequence_counts:
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrendSwap Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'TrendSwap exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrendSwap
provider_slug: trendswap-app
slug: trendswap-app-agentic-access
source_filename: trendswap-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trendswap-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 6\n    connected: 7\n  by_consequence:\n    write: 6\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generation/jobs\n  method: post\n  operationId: createGenerationJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generation/jobs\n  method: get\n  operationId: listGenerationJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generation/jobs/{id}\n  method: get\n  operationId: getGenerationJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/generation/jobs/{id}\n  method: delete\n  operationId: deleteGenerationJob\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/portraits\n  method: post\n  operationId: uploadPortrait\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/portraits/{id}\n  method: get\n  operationId: getPortrait\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/portraits/{id}\n  method: delete\n  operationId: deletePortrait\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/storage/upload-image\n  method: post\n  operationId: uploadImageAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/info\n  method: get\n  operationId: getUserInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId:\
  \ getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trendswap-app/agentic-access/trendswap-app-agentic-access.yml
summary_line: 13 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Video
- Meme
- Templates
---
