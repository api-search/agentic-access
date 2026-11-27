---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: trustbench-io-receipts-api-openapi.yml
  format: yaml
  label: TrustBench Receipts API
  slug: trustbench-io-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustbench-io/openapi/trustbench-io-receipts-api-openapi.yml
- filename: trustbench-io-routing-api-openapi.yml
  format: yaml
  label: TrustBench Routing API
  slug: trustbench-io-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustbench-io/openapi/trustbench-io-routing-api-openapi.yml
- filename: trustbench-io-telemetry-api-openapi.yml
  format: yaml
  label: TrustBench Telemetry API
  slug: trustbench-io-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustbench-io/openapi/trustbench-io-telemetry-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrustBench Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /verify
operation_count: 7
overview: 'TrustBench exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrustBench
provider_slug: trustbench-io
slug: trustbench-io-agentic-access
source_filename: trustbench-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/trustbench-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 2\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /route\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /route\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /route/settle\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receipts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rankings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trustbench-io/agentic-access/trustbench-io-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- FinTech
- Payments
- Blockchain
- Registry
- Telemetry
---
