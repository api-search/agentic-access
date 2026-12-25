---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: warpbuild-v1-runner-images-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runner Images API
  slug: warpbuild-v1-runner-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runner-images-api-openapi.yml
- filename: warpbuild-v1-runners-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Runners API
  slug: warpbuild-v1-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-runners-api-openapi.yml
- filename: warpbuild-v1-stacks-api-openapi.yml
  format: yaml
  label: WarpBuild v1 Stacks API
  slug: warpbuild-v1-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/warpbuild/openapi/warpbuild-v1-stacks-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WarpBuild Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'WarpBuild exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WarpBuild
provider_slug: warpbuild
slug: warpbuild-agentic-access
source_filename: warpbuild-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/warpbuild-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /runner-images\n  method: get\n  operationId: ListRunnerImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runner-images\n  method: post\n  operationId: CreateRunnerImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runner-images/{id}\n  method: get\n  operationId: GetRunnerImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runner-images/{id}\n  method: put\n  operationId: UpdateRunnerImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runner-images/{id}\n  method: delete\n  operationId: DeleteRunnerImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /runner_pool\n  method: get\n  operationId: ListRunnerPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runners\n  method: get\n  operationId: ListRunners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runners\n  method: post\n  operationId: SetupRunner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runners/{id}\n  method: get\n  operationId: GetRunner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /runners/{id}\n  method: delete\n  operationId: DeleteRunner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /runners/{id}\n  method: patch\n  operationId: UpdateRunner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stacks\n  method: get\n  operationId: ListStacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/warpbuild/agentic-access/warpbuild-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Company
- CI/CD
- GitHub Actions
- Build Runners
- Developer Tools
- DevOps
- Docker
- Cloud Infrastructure
- Caching
---
