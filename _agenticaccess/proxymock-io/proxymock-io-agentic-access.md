---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 5
api_specs:
- filename: proxymock-io-jobs-api-openapi.yml
  format: yaml
  label: proxymock Jobs API
  slug: proxymock-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-jobs-api-openapi.yml
- filename: proxymock-io-meta-api-openapi.yml
  format: yaml
  label: proxymock Meta API
  slug: proxymock-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-meta-api-openapi.yml
- filename: proxymock-io-mocks-api-openapi.yml
  format: yaml
  label: proxymock Mocks API
  slug: proxymock-io-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-mocks-api-openapi.yml
- filename: proxymock-io-replays-api-openapi.yml
  format: yaml
  label: proxymock Replays API
  slug: proxymock-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-replays-api-openapi.yml
- filename: proxymock-io-snapshots-api-openapi.yml
  format: yaml
  label: proxymock Snapshots API
  slug: proxymock-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxymock-io/openapi/proxymock-io-snapshots-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: proxymock Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/mocks/stop
operation_count: 13
overview: 'proxymock exposes 13 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: proxymock
provider_slug: proxymock-io
slug: proxymock-io-agentic-access
source_filename: proxymock-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/proxymock-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 5\n    acting: 8\n  by_consequence:\n    read: 5\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/docs\n  method: get\n  operationId: docs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: jobs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n\
  \  operationId: jobs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/cancel\n  method: post\n  operationId: jobs.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mocks/start\n  method: post\n  operationId: mocks.start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mocks/stop\n  method: post\n  operationId: mocks.stop\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/openapi.json\n  method: get\n  operationId: openapi.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/replays/run\n  method: post\n  operationId: replays.run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/replays/score\n  method: post\n  operationId: replays.score\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/snapshots/delete\n  method: post\n  operationId: snapshots.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/snapshots/list\n  method: post\n  operationId: snapshots.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots/pull\n  method: post\n  operationId: snapshots.pull\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/snapshots/push\n  method: post\n  operationId: snapshots.push\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/proxymock-io/agentic-access/proxymock-io-agentic-access.yml
summary_line: 13 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- API Mocking
- Traffic Replay
- Service Virtualization
- CLI
- Testing
- CI/CD
---
