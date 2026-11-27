---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: nuance-labs-browser-api-openapi.yml
  format: yaml
  label: Nuance Labs Browser API
  slug: nuance-labs-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance-labs/openapi/nuance-labs-browser-api-openapi.yml
- filename: nuance-labs-server-api-openapi.yml
  format: yaml
  label: Nuance Labs Server API
  slug: nuance-labs-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuance-labs/openapi/nuance-labs-server-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nuance Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Nuance Labs exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuance Labs
provider_slug: nuance-labs
slug: nuance-labs-agentic-access
source_filename: nuance-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/nuance-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /session-tokens\n  method: post\n  operationId: create-a-session-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversation\n  method: post\n  operationId: create-a-conversation\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversation/{conversation_id}\n  method: get\n  operationId: get-a-conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversation/{conversation_id}/events\n  method: get\n  operationId: follow-a-conversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversation/{conversation_id}/abandon\n  method: post\n  operationId: abandon-a-conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversation/{conversation_id}/transcript\n  method: get\n  operationId: get-a-transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations/active\n  method: get\n  operationId: list-active-conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversation/{conversation_id}/end\n  method: post\n  operationId: end-a-conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: get-your-usage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nuance-labs/agentic-access/nuance-labs-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Foundation Models
- Emotional Intelligence
- Conversational AI
- Multi-Modal
- Real-Time
- Seattle
---
