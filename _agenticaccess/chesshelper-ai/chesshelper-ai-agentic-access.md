---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: chesshelper-ai-images-api-openapi.yml
  format: yaml
  label: ChessHelper.ai Images API
  slug: chesshelper-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chesshelper-ai/openapi/chesshelper-ai-images-api-openapi.yml
- filename: chesshelper-ai-openings-api-openapi.yml
  format: yaml
  label: ChessHelper.ai Openings API
  slug: chesshelper-ai-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chesshelper-ai/openapi/chesshelper-ai-openings-api-openapi.yml
- filename: chesshelper-ai-positions-api-openapi.yml
  format: yaml
  label: ChessHelper.ai Positions API
  slug: chesshelper-ai-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chesshelper-ai/openapi/chesshelper-ai-positions-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChessHelper.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'ChessHelper.ai exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChessHelper.ai
provider_slug: chesshelper-ai
slug: chesshelper-ai-agentic-access
source_filename: chesshelper-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/chesshelper-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/v1/fen\n  method: get\n  operationId: getFenFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/opening\n  method: get\n  operationId: getOpening\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/board.svg\n  method: get\n  operationId:\
  \ getBoardSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/board.png\n  method: get\n  operationId: getBoardPng\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chesshelper-ai/agentic-access/chesshelper-ai-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Chess
- Open Source
- Free
---
