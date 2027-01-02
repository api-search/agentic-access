---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: nwsppr-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Agents API
  slug: nwsppr-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-agents-api-openapi.yml
- filename: nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
  format: yaml
  label: nwsppr Nwsppr API For AI Agents API
  slug: nwsppr-ai-nwsppr-api-for-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-nwsppr-api-for-ai-agents-api-openapi.yml
- filename: nwsppr-ai-pricing-json-api-openapi.yml
  format: yaml
  label: nwsppr Pricing.json API
  slug: nwsppr-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-pricing-json-api-openapi.yml
- filename: nwsppr-ai-stories-api-openapi.yml
  format: yaml
  label: nwsppr Stories API
  slug: nwsppr-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nwsppr-ai/openapi/nwsppr-ai-stories-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: nwsppr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/signup
operation_count: 5
overview: 'nwsppr exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: nwsppr
provider_slug: nwsppr-ai
slug: nwsppr-ai-agentic-access
source_filename: nwsppr-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/nwsppr-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agents/top-stories\n  method: get\n  operationId: todaysTopStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/signup\n  method: post\n  operationId: startSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pricing.json\n  method: get\n  operationId: pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories\n  method: get\n  operationId: paidStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: paidFrontPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nwsppr-ai/agentic-access/nwsppr-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- News
- Media Monitoring
- Competitive Intelligence
- Marketing
- MCP
- x402
- AI Agents
---
