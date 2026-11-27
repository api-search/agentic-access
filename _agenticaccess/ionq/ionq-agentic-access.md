---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: ionq-backends-api-openapi.yml
  format: yaml
  label: IonQ Backends API
  slug: ionq-backends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ionq/openapi/ionq-backends-api-openapi.yml
- filename: ionq-characterizations-api-openapi.yml
  format: yaml
  label: IonQ Characterizations API
  slug: ionq-characterizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ionq/openapi/ionq-characterizations-api-openapi.yml
- filename: ionq-jobs-api-openapi.yml
  format: yaml
  label: IonQ Jobs API
  slug: ionq-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ionq/openapi/ionq-jobs-api-openapi.yml
- filename: ionq-calibrations-api-openapi.yml
  format: yaml
  label: IonQ Calibrations API
  slug: ionq-calibrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ionq/openapi/ionq-calibrations-api-openapi.yml
consequence_counts:
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IonQ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'IonQ exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IonQ
provider_slug: ionq
slug: ionq-agentic-access
source_filename: ionq-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ionq-backends-api-openapi.yml, openapi/ionq-calibrations-api-openapi.yml, openapi/ionq-characterizations-api-openapi.yml,\n  openapi/ionq-jobs-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /backends\n  method: get\n  operationId: getBackends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calibrations\n  method: get\n  operationId: getCalibrations\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calibrations/current\n  method: get\n  operationId: getCurrentCalibration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /characterizations/backends/{backend}\n  method: get\n  operationId: getCharacterizationsForBackend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /characterizations/backends/{backend}/current\n  method: get\n  operationId: getCharacterizationsCurrentForBackend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /characterizations/{UUID}\n  method: get\n  operationId: getCharacterization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: delete\n  operationId: deleteManyjobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{UUID}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{UUID}\n  method: delete\n  operationId: deleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{UUID}/status/cancel\n  method: put\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/status/cancel\n  method: put\n  operationId: cancelManyJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ionq/agentic-access/ionq-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Quantum Computing
- Trapped Ion
- QPU
- ARIA
- Forte
- Tempo
- Quantum Cloud
- Cloud
- Hardware
- Public Company
---
