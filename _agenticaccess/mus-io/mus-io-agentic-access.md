---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: mus-io-guide-api-openapi.yml
  format: yaml
  label: MUS.IO Guide API
  slug: mus-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-guide-api-openapi.yml
- filename: mus-io-instruments-api-openapi.yml
  format: yaml
  label: MUS.IO Instruments API
  slug: mus-io-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-instruments-api-openapi.yml
- filename: mus-io-jobs-api-openapi.yml
  format: yaml
  label: MUS.IO Jobs API
  slug: mus-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-jobs-api-openapi.yml
- filename: mus-io-oauth-api-openapi.yml
  format: yaml
  label: MUS.IO OAuth API
  slug: mus-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-oauth-api-openapi.yml
- filename: mus-io-status-api-openapi.yml
  format: yaml
  label: MUS.IO Status API
  slug: mus-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-status-api-openapi.yml
- filename: mus-io-usage-api-openapi.yml
  format: yaml
  label: MUS.IO Usage API
  slug: mus-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MUS.IO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'MUS.IO exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MUS.IO
provider_slug: mus-io
slug: mus-io-agentic-access
source_filename: mus-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mus-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/instruments\n  method: get\n  operationId: search_instruments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/instruments/{instrument_id}\n  method: get\n  operationId: get_instrument_card\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/guide\n  method: get\n  operationId: get_playing_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: submit_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - render\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: delete\n  operationId: cancel_job_delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - render\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/outputs\n  method: get\n  operationId: get_outputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - render\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/status\n  method: get\n  operationId: get_status\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - render\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/device\n  method: post\n  operationId: device_authorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - render\n- path: /oauth/token\n  method: post\n  operationId: token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - render\n"
source_yaml_url: https://artifacts.apis.io/mus-io/agentic-access/mus-io-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Company
- Music
- Audio
- Sampled Instruments
- Music Notation
- AI Agents
- MCP
- Rendering
---
