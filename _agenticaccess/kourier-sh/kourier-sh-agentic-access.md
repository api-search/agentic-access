---
acting_count: 2
action_class_counts:
  acting: 2
api_specs:
- filename: kourier-sh-feedback-api-openapi.yml
  format: yaml
  label: Kourier Feedback API
  slug: kourier-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kourier-sh/openapi/kourier-sh-feedback-api-openapi.yml
- filename: kourier-sh-chat-completions-api-openapi.yml
  format: yaml
  label: Kourier Chat Completions API
  slug: kourier-sh-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kourier-sh/openapi/kourier-sh-chat-completions-api-openapi.yml
consequence_counts:
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kourier Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'Kourier exposes 2 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kourier
provider_slug: kourier-sh
slug: kourier-sh-agentic-access
source_filename: kourier-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/kourier-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 2\n  by_consequence:\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kourier-sh/agentic-access/kourier-sh-agentic-access.yml
summary_line: 2 operations · 2 acting
tags:
- Artificial Intelligence
- Inference
- OpenAI-Compatible
- Flat-rate
- Coding Agents
- Models
---
