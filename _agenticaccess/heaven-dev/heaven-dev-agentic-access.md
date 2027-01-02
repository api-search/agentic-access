---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 13
api_specs:
- filename: heaven-dev-project-api-openapi.yml
  format: yaml
  label: Heaven Project API
  slug: heaven-dev-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-project-api-openapi.yml
- filename: heaven-dev-runs-api-openapi.yml
  format: yaml
  label: Heaven Runs API
  slug: heaven-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-runs-api-openapi.yml
- filename: heaven-dev-sandbox-templates-api-openapi.yml
  format: yaml
  label: Heaven Sandbox Templates API
  slug: heaven-dev-sandbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandbox-templates-api-openapi.yml
- filename: heaven-dev-sandboxes-api-openapi.yml
  format: yaml
  label: Heaven Sandboxes API
  slug: heaven-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandboxes-api-openapi.yml
- filename: heaven-dev-snapshots-api-openapi.yml
  format: yaml
  label: Heaven Snapshots API
  slug: heaven-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-snapshots-api-openapi.yml
consequence_counts:
  physical: 3
  read: 13
  safety-critical: 3
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Heaven Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sandboxes/{id}/fork
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sandboxes/{id}/start
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/sandboxes/{id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sandboxes/{id}/jobs/{job}/input
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sandboxes/{id}/previews/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/sandboxes/{id}/transfer
operation_count: 34
overview: 'Heaven exposes 34 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Heaven
provider_slug: heaven-dev
slug: heaven-dev-agentic-access
source_filename: heaven-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/heaven-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 13\n    acting: 21\n  by_consequence:\n    read: 13\n    write: 15\n    safety-critical: 3\n    physical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v2/project\n  method: get\n  operationId: project_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/project/wallet\n  method: get\n  operationId: sandbox_wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v2/runs/{run}\n  method: get\n  operationId: sandbox_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/runs/{run}/cancel\n  method: post\n  operationId: sandbox_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandbox-templates\n  method: get\n  operationId: sandbox_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes\n  method: get\n  operationId: sandbox_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/sandboxes\n  method: post\n  operationId: sandbox_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}\n  method: delete\n  operationId: sandbox_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}\n  method: get\n  operationId: sandbox_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}\n  method: patch\n  operationId: sandbox_update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/exec\n  method: post\n  operationId: sandbox_exec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/files\n  method: get\n  operationId: sandbox_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}/files\n  method: post\n  operationId: sandbox_upload\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/fork\n  method: post\n  operationId: sandbox_fork\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/sandboxes/{id}/fs\n  method: post\n  operationId: sandbox_fs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/jobs\n  method:\
  \ get\n  operationId: sandbox_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}/jobs/{job}\n  method: get\n  operationId: sandbox_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}/jobs/{job}/cancel\n  method: post\n  operationId: sandbox_cancel-job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/jobs/{job}/input\n  method: post\n  operationId: sandbox_input\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/jobs/{job}/logs\n  method: get\n  operationId: sandbox_logs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}/pause\n  method: post\n  operationId: sandbox_pause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/previews\n  method: get\n  operationId: sandbox_previews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/sandboxes/{id}/previews\n  method: post\n  operationId: sandbox_preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/previews/withdraw\n  method: post\n  operationId: sandbox_withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/resume\n  method: post\n  operationId: sandbox_resume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/snapshots\n  method: post\n  operationId: sandbox_snapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/ssh\n  method: post\n  operationId: sandbox_ssh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/start\n  method: post\n  operationId: sandbox_start\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/sandboxes/{id}/stop\n  method: post\n  operationId: sandbox_stop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/sandboxes/{id}/storage\n  method: get\n  operationId: sandbox_storage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/sandboxes/{id}/terminal\n  method: post\n  operationId: sandbox_terminal\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/sandboxes/{id}/transfer\n  method: post\n  operationId: sandbox_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/snapshots\n  method: get\n  operationId: sandbox_snapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/snapshots/{snapshot}\n  method: delete\n  operationId: sandbox_delete-snapshot\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/heaven-dev/agentic-access/heaven-dev-agentic-access.yml
summary_line: 34 operations · 21 acting · 3 human-in-the-loop
tags:
- Sandbox
- Virtual Machines
- AI Agents
- Code Execution
- MCP
- Developer Tools
- CI/CD
- Cloud Infrastructure
---
