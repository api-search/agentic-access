---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: callbook-ai-calls-api-openapi.yml
  format: yaml
  label: Callbook AI Calls API
  slug: callbook-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-calls-api-openapi.yml
- filename: callbook-ai-voice-notes-api-openapi.yml
  format: yaml
  label: Callbook AI Voice Notes API
  slug: callbook-ai-voice-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-voice-notes-api-openapi.yml
- filename: callbook-ai-webhooks-api-openapi.yml
  format: yaml
  label: Callbook AI Webhooks API
  slug: callbook-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Callbook AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Callbook AI exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Callbook AI
provider_slug: callbook-ai
slug: callbook-ai-agentic-access
source_filename: callbook-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/callbook-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /crm/webhook/new_call/api/{ASSISTANT_ID}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/call_results\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls/client/{client_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate_voice_note\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /list_voices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/callbook-ai/agentic-access/callbook-ai-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Collection
- Fintech
---
