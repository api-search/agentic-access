---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: globalping-io-limits-api-openapi.yml
  format: yaml
  label: Globalping Limits API
  slug: globalping-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalping-io/openapi/globalping-io-limits-api-openapi.yml
- filename: globalping-io-measurements-api-openapi.yml
  format: yaml
  label: Globalping Measurements API
  slug: globalping-io-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalping-io/openapi/globalping-io-measurements-api-openapi.yml
- filename: globalping-io-probes-api-openapi.yml
  format: yaml
  label: Globalping Probes API
  slug: globalping-io-probes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globalping-io/openapi/globalping-io-probes-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Globalping Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Globalping exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Globalping
provider_slug: globalping-io
slug: globalping-io-agentic-access
source_filename: globalping-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/globalping-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 1\n    connected: 3\n  by_consequence:\n    write: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/measurements\n  method: post\n  operationId: createMeasurement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - measurements\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/measurements/{id}\n  method: get\n  operationId: getMeasurement\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/probes\n  method: get\n  operationId: listProbes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/globalping-io/agentic-access/globalping-io-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Company
- Networks
- Monitoring
- Open Source
- Free
---
