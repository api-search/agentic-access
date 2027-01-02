---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: igli-app-conversions-api-openapi.yml
  format: yaml
  label: igli.app Conversions API
  slug: igli-app-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-conversions-api-openapi.yml
- filename: igli-app-profiles-api-openapi.yml
  format: yaml
  label: igli.app Profiles API
  slug: igli-app-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-profiles-api-openapi.yml
- filename: igli-app-webhooks-api-openapi.yml
  format: yaml
  label: igli.app Webhooks API
  slug: igli-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/igli-app/openapi/igli-app-webhooks-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: igli.app Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'igli.app exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: igli.app
provider_slug: igli-app
slug: igli-app-agentic-access
source_filename: igli-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/igli-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/batch\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/{id}\n  method: get\n  operationId: getConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile-extractions\n  method: post\n  operationId: createProfileExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile-monitors\n  method: post\n  operationId: createProfileMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/igli-app/agentic-access/igli-app-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Content Conversion
- Instagram
- LinkedIn
---
