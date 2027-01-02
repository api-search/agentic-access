---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: pauhu-ai-dcat-api-openapi.yml
  format: yaml
  label: Pauhu AI Dcat API
  slug: pauhu-ai-dcat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-dcat-api-openapi.yml
- filename: pauhu-ai-lds-api-openapi.yml
  format: yaml
  label: Pauhu AI Lds API
  slug: pauhu-ai-lds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-lds-api-openapi.yml
- filename: pauhu-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Pauhu AI Chat Completions API
  slug: pauhu-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-chat-completions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pauhu AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat/completions
operation_count: 3
overview: 'Pauhu AI exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pauhu AI
provider_slug: pauhu-ai
slug: pauhu-ai-agentic-access
source_filename: pauhu-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pauhu-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /lds/_catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dcat/catalog/{product_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pauhu-ai/agentic-access/pauhu-ai-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Artificial Intelligence
- Knowledge
- Citations
- Machine Learning
- Developer Tools
---
