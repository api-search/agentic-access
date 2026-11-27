---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: computegpu-com-gpu-api-openapi.yml
  format: yaml
  label: ComputeGpu Gpu API
  slug: computegpu-com-gpu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computegpu-com/openapi/computegpu-com-gpu-api-openapi.yml
- filename: computegpu-com-signup-api-openapi.yml
  format: yaml
  label: ComputeGpu Signup API
  slug: computegpu-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computegpu-com/openapi/computegpu-com-signup-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ComputeGpu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/gpu/pods/{id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/gpu/deploy
operation_count: 10
overview: 'ComputeGpu exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ComputeGpu
provider_slug: computegpu-com
slug: computegpu-com-agentic-access
source_filename: computegpu-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/computegpu-com-gpu-api-openapi.yml, openapi/computegpu-com-signup-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 4\n    acting: 6\n  by_consequence:\n    read: 4\n    physical: 1\n    safety-critical: 1\n    write: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/gpu/types\n  method: get\n  operationId: listGpuTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpu/cheapest\n  method: get\n  operationId: cheapestGpu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpu/deploy\n  method: post\n  operationId: deployGpu\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gpu/pods\n  method: get\n  operationId: listPods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpu/pods/{id}/stop\n  method: put\n  operationId: stopPod\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/v1/gpu/pods/{id}\n  method: delete\n  operationId: destroyPod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gpu/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gpu/account/resend-verify\n  method: post\n  operationId: resendVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/gpu/billing/request-topup\n  method: post\n  operationId: requestTopup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signup\n  method: post\n  operationId: agentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/computegpu-com/agentic-access/computegpu-com-agentic-access.yml
summary_line: 10 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- GPU Cloud
- AI Infrastructure
- Compute
- Machine Learning
- Inference
- LLM
- MCP
- CLI
---
