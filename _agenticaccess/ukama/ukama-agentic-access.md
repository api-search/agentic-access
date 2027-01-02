---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 21
api_specs:
- filename: ukama-exec-api-openapi.yml
  format: yaml
  label: Ukama Exec API
  slug: ukama-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-exec-api-openapi.yml
- filename: ukama-level-api-openapi.yml
  format: yaml
  label: Ukama Level API
  slug: ukama-level-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-level-api-openapi.yml
- filename: ukama-nodeinfo-api-openapi.yml
  format: yaml
  label: Ukama NodeInfo API
  slug: ukama-nodeinfo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-nodeinfo-api-openapi.yml
- filename: ukama-ready-api-openapi.yml
  format: yaml
  label: Ukama Ready API
  slug: ukama-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-ready-api-openapi.yml
- filename: ukama-terminate-api-openapi.yml
  format: yaml
  label: Ukama Terminate API
  slug: ukama-terminate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-terminate-api-openapi.yml
- filename: ukama-update-api-openapi.yml
  format: yaml
  label: Ukama Update API
  slug: ukama-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-update-api-openapi.yml
- filename: ukama-ping-api-openapi.yml
  format: yaml
  label: Ukama Ping API
  slug: ukama-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-ping-api-openapi.yml
- filename: ukama-reboot-api-openapi.yml
  format: yaml
  label: Ukama Reboot API
  slug: ukama-reboot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-reboot-api-openapi.yml
- filename: ukama-status-api-openapi.yml
  format: yaml
  label: Ukama Status API
  slug: ukama-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-status-api-openapi.yml
- filename: ukama-version-api-openapi.yml
  format: yaml
  label: Ukama Version API
  slug: ukama-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukama/openapi/ukama-version-api-openapi.yml
consequence_counts:
  read: 21
  safety-critical: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Ukama Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/exec/{space}/{name}/{tag}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/reboot/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/terminate/{space}/{name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/update/{space}/{name}/{tag}
operation_count: 27
overview: 'Ukama exposes 27 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 1 write, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ukama
provider_slug: ukama
slug: ukama-agentic-access
source_filename: ukama-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ukama-bootstrap-openapi.yml, openapi/ukama-deviced-client-openapi.yml, openapi/ukama-deviced-openapi.yml,\n  openapi/ukama-lookoutd-openapi.yml, openapi/ukama-meshd-openapi.yml, openapi/ukama-noded-openapi.yml,\n  openapi/ukama-rlog-admin-openapi.yml, openapi/ukama-starterd-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 21\n    acting: 6\n  by_consequence:\n    read: 21\n    safety-critical: 5\n    write: 1\n  human_in_the_loop_required: 5\noperations:\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reboot\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reboot/{id}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ready\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nodeinfo\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/level\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/level/{level}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status/{space}/{name}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terminate/{space}/{name}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /v1/exec/{space}/{name}/{tag}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/update/{space}/{name}/{tag}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ukama/agentic-access/ukama-agentic-access.yml
summary_line: 27 operations · 6 acting · 5 human-in-the-loop
tags:
- Company
- Telecommunications
- LTE
- Cellular Networks
- Open Source
- Mobile Core
- Connectivity
- gRPC
- GraphQL
---
