---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 1
api_specs:
- filename: castpitch-dev-tools-api-openapi.yml
  format: yaml
  label: CastPitch Tools API
  slug: castpitch-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castpitch-dev/openapi/castpitch-dev-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CastPitch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/enrich_verified_booking_contact
operation_count: 4
overview: 'CastPitch exposes 4 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CastPitch
provider_slug: castpitch-dev
slug: castpitch-dev-agentic-access
source_filename: castpitch-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/castpitch-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 3\n    connected: 1\n  by_consequence:\n    write: 2\n    read: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools/castpitch_quote\n  method: post\n  operationId: castpitch_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/search_podcast_transcripts\n  method: post\n  operationId: search_podcast_transcripts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/discover_beat_journalists\n  method: post\n  operationId: discover_beat_journalists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/enrich_verified_booking_contact\n  method: post\n  operationId: enrich_verified_booking_contact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/castpitch-dev/agentic-access/castpitch-dev-agentic-access.yml
summary_line: 4 operations · 3 acting
tags:
- Company
- Podcasts
- Public Relations
- Journalists
- Email Verification
- MCP
- Agents
- Media Research
---
