---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: cetech-ai-agent-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Agent API
  slug: cetech-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-agent-api-openapi.yml
- filename: cetech-ai-health-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Health API
  slug: cetech-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-health-api-openapi.yml
- filename: cetech-ai-status-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Status API
  slug: cetech-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-status-api-openapi.yml
- filename: cetech-ai-tools-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Tools API
  slug: cetech-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-tools-api-openapi.yml
- filename: cetech-ai-validation-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Validation API
  slug: cetech-ai-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-validation-api-openapi.yml
- filename: cetech-ai-verdict-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Verdict API
  slug: cetech-ai-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-verdict-api-openapi.yml
- filename: cetech-ai-verify-api-openapi.yml
  format: yaml
  label: Cyan Eclipse Technologies Verify API
  slug: cetech-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cetech-ai/openapi/cetech-ai-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cyan Eclipse Technologies Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/recall-check
operation_count: 14
overview: 'Cyan Eclipse Technologies exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cyan Eclipse Technologies
provider_slug: cetech-ai
slug: cetech-ai-agentic-access
source_filename: cetech-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cetech-ai-ground-truth-api-openapi.yml, openapi/cetech-ai-trust-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    physical: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/tools/recall-check\n  method: post\n  operationId: recallCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/sanctions-check\n  method: post\n  operationId: sanctionsCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/tender-search\n  method: post\n  operationId: tenderSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/duty-get\n  method: post\n  operationId: dutyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/duty-search\n  method: post\n  operationId: dutySearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/duty-watch\n  method: post\n  operationId: dutyWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: trust_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: get\n  operationId: trust_verify_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verdict\n  method: get\n  operationId: trust_get_bench_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validation\n  method: get\n  operationId: trust_get_validation_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent\n \
  \ method: get\n  operationId: trust_resolve_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cetech-ai/agentic-access/cetech-ai-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Company
- Provenance
- Sanctions Screening
- MCP
- Agentic Payments
- Data Verification
- Compliance
- Procurement
- Product Recalls
- x402
---
