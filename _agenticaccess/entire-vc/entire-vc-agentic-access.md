---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: entire-vc-check-store-api-openapi.yml
  format: yaml
  label: Entire VC Check Store API
  slug: entire-vc-check-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entire-vc/openapi/entire-vc-check-store-api-openapi.yml
- filename: entire-vc-d-api-openapi.yml
  format: yaml
  label: Entire VC D API
  slug: entire-vc-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entire-vc/openapi/entire-vc-d-api-openapi.yml
- filename: entire-vc-doc-api-openapi.yml
  format: yaml
  label: Entire VC Doc API
  slug: entire-vc-doc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entire-vc/openapi/entire-vc-doc-api-openapi.yml
- filename: entire-vc-ready-api-openapi.yml
  format: yaml
  label: Entire VC Ready API
  slug: entire-vc-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entire-vc/openapi/entire-vc-ready-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Entire VC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Entire VC exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Entire VC
provider_slug: entire-vc
slug: entire-vc-agentic-access
source_filename: entire-vc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/entire-vc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /doc/new\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /doc/{docId}/auth\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ready\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /check_store\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check_store\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{docId}/as-update\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /d/{docId}/update\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /d/{docId}/versions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /d/{docId}/ws/{docId2}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/entire-vc/agentic-access/entire-vc-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- AI toolbox
- Task Management
- Collaboration
- Open Source
- Community
- Workflow catalog
---
