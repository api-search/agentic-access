---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: muziekmakenmetai-nl-account-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Account API
  slug: muziekmakenmetai-nl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-account-api-openapi.yml
- filename: muziekmakenmetai-nl-capabilities-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Capabilities API
  slug: muziekmakenmetai-nl-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-capabilities-api-openapi.yml
- filename: muziekmakenmetai-nl-music-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Music API
  slug: muziekmakenmetai-nl-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-music-api-openapi.yml
- filename: muziekmakenmetai-nl-webhook-api-openapi.yml
  format: yaml
  label: Muziek maken met AI Webhook API
  slug: muziekmakenmetai-nl-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/muziekmakenmetai-nl/openapi/muziekmakenmetai-nl-webhook-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Muziek maken met AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Muziek maken met AI exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Muziek maken met AI
provider_slug: muziekmakenmetai-nl
slug: muziekmakenmetai-nl-agentic-access
source_filename: muziekmakenmetai-nl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/muziekmakenmetai-nl-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /music/generations/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /music/generations/{id}/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /capabilities/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/muziekmakenmetai-nl/agentic-access/muziekmakenmetai-nl-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Artificial Intelligence
- Music
- Generation
- Netherlands
---
