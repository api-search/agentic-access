---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: coupondroid-de-a2a-api-openapi.yml
  format: yaml
  label: Coupondroid Deutschland A2a API
  slug: coupondroid-de-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-de/openapi/coupondroid-de-a2a-api-openapi.yml
- filename: coupondroid-de-auth-md-api-openapi.yml
  format: yaml
  label: Coupondroid Deutschland Auth.md API
  slug: coupondroid-de-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-de/openapi/coupondroid-de-auth-md-api-openapi.yml
- filename: coupondroid-de-llms-txt-api-openapi.yml
  format: yaml
  label: Coupondroid Deutschland Llms.txt API
  slug: coupondroid-de-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-de/openapi/coupondroid-de-llms-txt-api-openapi.yml
- filename: coupondroid-de-mcp-api-openapi.yml
  format: yaml
  label: Coupondroid Deutschland MCP API
  slug: coupondroid-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-de/openapi/coupondroid-de-mcp-api-openapi.yml
- filename: coupondroid-de-well-known-api-openapi.yml
  format: yaml
  label: Coupondroid Deutschland .well Known API
  slug: coupondroid-de-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-de/openapi/coupondroid-de-well-known-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coupondroid Deutschland Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Coupondroid Deutschland exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coupondroid Deutschland
provider_slug: coupondroid-de
slug: coupondroid-de-agentic-access
source_filename: coupondroid-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/coupondroid-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 3\n    connected: 6\n  by_consequence:\n    write: 3\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp/public\n  method: post\n  operationId: publicMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2aAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: managementMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/public/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth.md\n\
  \  method: get\n  operationId: authMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: agentSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coupondroid-de/agentic-access/coupondroid-de-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Coupons
- Deals
- Discounts
- E-Commerce
- Germany
- Shopping
- Vouchers
---
