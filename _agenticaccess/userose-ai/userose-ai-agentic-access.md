---
acting_count: 0
action_class_counts:
  connected: 1
api_specs:
- filename: userose-ai-ask-api-openapi.yml
  format: yaml
  label: Rose Ask API
  slug: userose-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userose-ai/openapi/userose-ai-ask-api-openapi.yml
consequence_counts:
  read: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rose Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Rose exposes 1 API operation that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rose
provider_slug: userose-ai
slug: userose-ai-agentic-access
source_filename: userose-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/userose-ai-ask-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    connected: 1\n  by_consequence:\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /{domain}/ask/{question}\n  method: get\n  operationId: askWebsiteAgentInPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/userose-ai/agentic-access/userose-ai-agentic-access.yml
summary_line: 1 operation
tags:
- Company
- Artificial Intelligence
- AI Agents
- Marketing
- Sales
- Lead Qualification
- Conversational AI
- MCP
- B2B
---
