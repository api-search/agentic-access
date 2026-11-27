---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: farpy-com-api-keys-api-openapi.yml
  format: yaml
  label: Farpy Api Keys API
  slug: farpy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-api-keys-api-openapi.yml
- filename: farpy-com-capabilities-api-openapi.yml
  format: yaml
  label: Farpy Capabilities API
  slug: farpy-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-capabilities-api-openapi.yml
- filename: farpy-com-health-api-openapi.yml
  format: yaml
  label: Farpy Health API
  slug: farpy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-health-api-openapi.yml
- filename: farpy-com-limits-api-openapi.yml
  format: yaml
  label: Farpy Limits API
  slug: farpy-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-limits-api-openapi.yml
- filename: farpy-com-pricing-api-openapi.yml
  format: yaml
  label: Farpy Pricing API
  slug: farpy-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-pricing-api-openapi.yml
- filename: farpy-com-renders-api-openapi.yml
  format: yaml
  label: Farpy Renders API
  slug: farpy-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-renders-api-openapi.yml
- filename: farpy-com-workspace-api-openapi.yml
  format: yaml
  label: Farpy Workspace API
  slug: farpy-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-workspace-api-openapi.yml
consequence_counts:
  read: 10
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Farpy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api-keys/{key_id}
operation_count: 16
overview: 'Farpy exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Farpy
provider_slug: farpy-com
slug: farpy-com-agentic-access
source_filename: farpy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/farpy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method:\
  \ get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /limits\n  method: get\n  operationId: getLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders/preflight\n  method: post\n  operationId: preflightRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders\n  method: post\n  operationId: createRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/{job_id}/submit\n  method: post\n  operationId: submitRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/{job_id}/cancel\n  method: post\n  operationId: cancelRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /renders/{job_id}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /renders/{job_id}/download\n  method: get\n  operationId: getRenderDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders/{job_id}/receipt\n  method: get\n  operationId: getRenderReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /renders/{job_id}/proof\n  method: get\n  operationId: getRenderProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/renders\n  method: get\n  operationId: listWorkspaceRenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/{key_id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/farpy-com/agentic-access/farpy-com-agentic-access.yml
summary_line: 16 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- GPU
- Rendering
- Blender
- Cloud
---
